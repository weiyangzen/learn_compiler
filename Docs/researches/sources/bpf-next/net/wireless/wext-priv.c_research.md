# Research: sources/bpf-next/net/wireless/wext-priv.c

Source group: `group-004158-dbcbe5b0c60f`
Grouped report: `Docs/researches/groups/group-004158-dbcbe5b0c60f_research.md`

## `sources/bpf-next/net/wireless/wext-priv.c`
- Purpose: wrappers for private WEXT ioctls, including userspace buffer sizing/copying and compat translation.
- Important symbols/config: `iw_handler_get_private()` exports driver `private_args`; `get_priv_descr_and_size()` decides whether args fit inline in `iwreq` or need heap storage; `ioctl_private_call()` and `compat_private_call()` dispatch to handlers and apply `call_commit_handler()`.
- Dependencies/integration: depends on `dev->wireless_handlers->private_args`, WEXT private argument encoding (`IW_PRIV_*`), and the commit helper from `wext-core.c`.
- Risks/study notes: private ioctl ABI is driver-defined and fragile; size handling mixes fixed-size inline payloads with pointer-based `iw_point`, so descriptor correctness in drivers is critical.
