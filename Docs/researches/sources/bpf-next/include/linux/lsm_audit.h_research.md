# Research: sources/bpf-next/include/linux/lsm_audit.h

Source group: `group-003771-6649783570b4`
Grouped report: `Docs/researches/groups/group-003771-6649783570b4_research.md`

## `sources/bpf-next/include/linux/lsm_audit.h`
- Purpose: common audit-data structures and logging entry points shared across LSMs.
- Important symbols: transport-specific audit structs (`lsm_network_audit`, `lsm_ioctlop_audit`, etc.), `struct common_audit_data` with `type` tag and union payloads, `common_lsm_audit()`, `audit_log_lsm_data()`.
- Dependencies/integration: hooks into audit, networking, paths, keys, IB, and per-LSM audit extension pointers; functions stub out when `CONFIG_AUDIT` is off.
- Risks/study notes: tagged union discipline is critical; per-LSM pointer slots are also config-dependent, so misuse can silently become dead fields in some builds.
