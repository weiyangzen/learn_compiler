# Research: sources/bpf-next/fs/cachefiles/daemon.c

Source group: `group-003551-b237bf66ab3b`
Grouped report: `Docs/researches/groups/group-003551-b237bf66ab3b_research.md`

## `sources/bpf-next/fs/cachefiles/daemon.c`
- **Purpose:** Implements the `/dev/cachefiles` daemon control interface used by `cachefilesd`.
- **Important symbols:** `cachefiles_daemon_fops`; open/release/read/write/poll handlers; command table `cachefiles_daemon_cmds`; config handlers for `frun/fcull/fstop/brun/bcull/bstop`, `dir`, `secctx`, `tag`, `bind`, `cull`, `inuse`, `debug`; lifecycle helpers `cachefiles_flush_reqs()`, `cachefiles_{get,put}_unbind_pincount()`.
- **Dependencies:** Capability check `CAP_SYS_ADMIN`, xarray for on-demand requests, security secctx conversion, current working directory for `cull`/`inuse`, and optional `ondemand.c` commands.
- **Integration role:** Central control plane. `open` allocates `struct cachefiles_cache`, sets defaults, and owns the singleton daemon session. `bind` transitions to live cache registration via `cachefiles_add_cache()`. `poll` exposes state-change/culling and on-demand request readiness.
- **Risks:** User-command parsing is intentionally simple; invalid state transitions are rejected but many operations depend on flag checks (`READY`, `DEAD`, `ONDEMAND_MODE`). Release ordering matters: it sets `DEAD`, may flush on-demand requests, then tears down via the unbind refcount path.
- **Study notes:** Use this file as the operator-facing API reference; the command table is the fastest way to discover supported control verbs and which subsystems they touch.
