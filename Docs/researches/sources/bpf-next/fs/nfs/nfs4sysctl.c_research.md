# Research: sources/bpf-next/fs/nfs/nfs4sysctl.c

Source group: `group-003613-025797349a18`
Grouped report: `Docs/researches/groups/group-003613-025797349a18_research.md`

## `sources/bpf-next/fs/nfs/nfs4sysctl.c`
Purpose: exposes a small sysctl interface for NFSv4 runtime tuning.

Important symbols/configuration:
- Sysctl entries under `fs/nfs`:
  - `nfs_callback_tcpport` bound to `nfs_callback_set_tcpport`, validated by `proc_dointvec_minmax` with range `[0, 65535]`.
  - `idmap_cache_timeout` bound to `nfs_idmap_cache_timeout`, plain `proc_dointvec`.
- Registration helpers: `nfs4_register_sysctl()`, `nfs4_unregister_sysctl()`.

Dependencies/integration:
- Depends on globals from callback and idmap code.
- Called during module init/exit from `nfs4super.c`.

Risks:
- Minimal validation beyond integer range on callback port.
- Global `ctl_table_header *` lifecycle must stay paired across init/exit.

Study notes:
- This file is configuration plumbing only; policy lives in the referenced global variables/users elsewhere.
