# Research: sources/bpf-next/include/linux/devpts_fs.h

Source group: `group-003753-b1a094427bf9`
Grouped report: `Docs/researches/groups/group-003753-b1a094427bf9_research.md`

## `sources/bpf-next/include/linux/devpts_fs.h`
Purpose: public kernel interface for devpts/Unix98 PTY helpers. Most declarations exist only when `CONFIG_UNIX98_PTYS` is enabled.

Important symbols: `devpts_mntget()`, `devpts_acquire()/release()`, PTY index allocation helpers, PTY dentry lifecycle (`devpts_pty_new()`, `devpts_pty_kill()`), private-data accessor `devpts_get_priv()`, and `ptm_open_peer()`. The disabled-config fallback only stubs `ptm_open_peer()` to `-EIO`.

Integration role: pty and filesystem code use this as the shared boundary to devpts internals without exposing structure layouts. Risk is configuration sensitivity: only one API gets a stub in the `#else`, so callers of the other functions must already be gated by `CONFIG_UNIX98_PTYS`.

Study notes: `struct pts_fs_info` is intentionally opaque here; ownership and mount semantics live elsewhere.
