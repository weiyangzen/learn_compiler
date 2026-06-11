# Research: sources/bpf-next/security/min_addr.c

Source group: `group-004199-b46b64aa2374`
Grouped report: `Docs/researches/groups/group-004199-b46b64aa2374_research.md`

## `sources/bpf-next/security/min_addr.c`
- Purpose: owns the effective low-address mmap floor used to protect low virtual memory from userspace mappings.
- Important symbols/config: globals `mmap_min_addr`, `dac_mmap_min_addr`, `CONFIG_DEFAULT_MMAP_MIN_ADDR`, optional `CONFIG_LSM_MMAP_MIN_ADDR`; helper `update_mmap_min_addr()` computes `max(dac, lsm)`.
- Dependencies/integration: wired into `/proc/sys/vm/mmap_min_addr` via `register_sysctl_init("vm", ...)`; write path goes through `mmap_min_addr_handler()` and `proc_doulongvec_minmax()`.
- Risks/study notes: only callers with `CAP_SYS_RAWIO` may write. The effective exported limit is not the sysctl value directly when `CONFIG_LSM_MMAP_MIN_ADDR` is set, so debugging mmap failures needs both compile-time and runtime values.
