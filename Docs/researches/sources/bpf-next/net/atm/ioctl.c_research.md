# Research: sources/bpf-next/net/atm/ioctl.c

Source group: `group-004026-e3c2ab4e1bfe`
Grouped report: `Docs/researches/groups/group-004026-e3c2ab4e1bfe_research.md`

## `sources/bpf-next/net/atm/ioctl.c`
- Purpose: ioctl dispatcher for ATM sockets, including VCC-local ioctls, pluggable ATM backend ioctls, device ioctls, and compat translation.
- Important symbols: `register_atm_ioctl()` / `deregister_atm_ioctl()` manage a module-extensible `ioctl_list`; `do_vcc_ioctl()` handles `SIOCOUTQ`, `SIOCINQ`, signaling daemon attach, backend autoload, `ATM_GETNAMES`, and per-device `atm_dev_ioctl()`.
- Dependencies: uses `resources.c` for `atm_getnames()`/`atm_dev_ioctl()`, `signaling.c` for `sigd_attach()`, and optional `CONFIG_COMPAT` translation structs/APIs.
- Integration role: extension point for modules like PPPoATM; common ioctl entry for both PVC and SVC sockets.
- Risks: compat handling is explicitly described as duplicated/incomplete; `ATMSIGD_CTRL` is security-sensitive because kernel pointers are exposed as opaque tokens; plugin ioctl modules run under a global mutex and dynamic module refs.
- Study notes: read `do_vcc_ioctl()` first, then compat fallback `do_atm_ioctl()`; backend setup is only partially handled here, final backend-specific work is delegated to registered ioctl handlers.
