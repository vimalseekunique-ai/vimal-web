/* Unified Supabase Cloud Bridge (read-only for public index.html; auth + publish for admin.html) */
(() => {
  const cfg = window.CONFIG || {};
  const url = typeof cfg.url === 'string' ? cfg.url.trim() : '';
  const key = typeof cfg.key === 'string' ? cfg.key.trim() : '';
  const isHttpsUrl = /^https:\/\/[^/\s]+/i.test(url);

  let client = null;
  const getClient = () => {
    if (client) return client;
    if (!isHttpsUrl || !key || !window.supabase || typeof window.supabase.createClient !== 'function') return null;
    try {
      client = window.supabase.createClient(url, key);
      return client;
    } catch {
      return null;
    }
  };

  window.SPS_CLOUD = {
    hasKeys: () => Boolean(isHttpsUrl && key),
    isConfigured: () => Boolean(getClient()),

    async fetchSite() {
      const db = getClient();
      if (!db) return { configured: false, data: null, updatedAt: null, error: null };
      try {
        const { data: row, error } = await db
          .from('site')
          .select('data, updated_at')
          .eq('id', 1)
          .single();
        if (error) return { configured: true, data: null, updatedAt: null, error };
        const hasPayload = row && row.data && typeof row.data === 'object' && Object.keys(row.data).length > 0;
        return { configured: true, data: hasPayload ? row.data : null, updatedAt: row?.updated_at || null, error: null };
      } catch (error) {
        return { configured: true, data: null, updatedAt: null, error };
      }
    },

    async getSession() {
      const db = getClient();
      if (!db) return null;
      try {
        const { data } = await db.auth.getSession();
        return data?.session || null;
      } catch {
        return null;
      }
    },

    async signIn(email, password) {
      const db = getClient();
      if (!db) return { session: null, error: new Error('Supabase is not configured in config.js.') };
      const { data, error } = await db.auth.signInWithPassword({ email: String(email || '').trim(), password: String(password || '') });
      return { session: data?.session || null, error: error || null };
    },

    async signOut() {
      const db = getClient();
      if (!db) return;
      try { await db.auth.signOut(); } catch {}
    },

    async publishSite(payload) {
      const db = getClient();
      if (!db) return { ok: false, error: new Error('Supabase is not configured in config.js.') };
      const jsonSize = JSON.stringify(payload).length;
      if (jsonSize > 4500000) {
        return {
          ok: false,
          error: new Error('Data size is too large (>4.5MB). Use YouTube / Google Drive links for big videos or PDFs.')
        };
      }
      const { data: rows, error } = await db
        .from('site')
        .update({ data: payload, updated_at: new Date().toISOString() })
        .eq('id', 1)
        .select('id, updated_at');
      if (error) return { ok: false, error };
      if (!Array.isArray(rows) || !rows.length) {
        return {
          ok: false,
          error: new Error('Update blocked by Supabase RLS. Check setup.sql User UID and login with your admin email.')
        };
      }
      return { ok: true, updatedAt: rows[0]?.updated_at || new Date().toISOString(), error: null };
    }
  };
})();
