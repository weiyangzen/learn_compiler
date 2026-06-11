# Research: sources/bpf-next/security/lsm_syscalls.c

Source group: `group-004199-b46b64aa2374`
Grouped report: `Docs/researches/groups/group-004199-b46b64aa2374_research.md`

## `sources/bpf-next/security/lsm_syscalls.c`
- Purpose: thin syscall layer for the newer LSM userspace API. It maps attribute names to numeric IDs and forwards `lsm_set_self_attr`, `lsm_get_self_attr`, and `lsm_list_modules` to core security code.
- Important symbols: `lsm_name_to_attr()`, `SYSCALL_DEFINE4(lsm_set_self_attr, ...)`, `SYSCALL_DEFINE4(lsm_get_self_attr, ...)`, `SYSCALL_DEFINE3(lsm_list_modules, ...)`, `lsm_active_cnt`, `lsm_idlist`.
- Dependencies/integration: relies on `uapi/linux/lsm.h` for `LSM_ATTR_*` and on `security_setselfattr()` / `security_getselfattr()` implemented in `security/security.c`. `lsm_list_modules()` exposes active LSM IDs assembled by core LSM registration.
- Risks/study notes: `lsm_list_modules()` is strict about `flags == 0`, uses `get_user()`/`put_user()` for ABI-safe sizing, and returns element count rather than byte count. Keep it in sync with the core semantics in `security.c`.
