# Research: sources/bpf-next/fs/fuse/sysctl.c

Source group: `group-003587-5c58269d2986`
Grouped report: `Docs/researches/groups/group-003587-5c58269d2986_research.md`

## `sources/bpf-next/fs/fuse/sysctl.c`
- Purpose: registers `/proc/sys/fs/fuse/*` sysctls for global FUSE tunables.
- Important symbols/config: `fuse_sysctl_table`, `fuse_sysctl_register`, `fuse_sysctl_unregister`; exposed knobs are `max_pages_limit`, `default_request_timeout`, and `max_request_timeout`.
- Dependencies/integration: binds directly to globals `fuse_max_pages_limit`, `fuse_default_req_timeout`, and `fuse_max_req_timeout` via `proc_douintvec_minmax`.
- Risks: limits are capped to `u16`-shaped protocol ranges (`65535`), matching comments about `fuse_init_out`; invalid registration returns `-ENOMEM`.
- Study notes: this is pure control-plane code; no per-mount behavior is here.
