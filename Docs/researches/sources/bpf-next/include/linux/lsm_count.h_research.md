# Research: sources/bpf-next/include/linux/lsm_count.h

Source group: `group-003771-6649783570b4`
Grouped report: `Docs/researches/groups/group-003771-6649783570b4_research.md`

## `sources/bpf-next/include/linux/lsm_count.h`
- Purpose: compile-time counting of enabled LSMs to size static-call tables and related arrays.
- Important symbols: per-LSM `*_ENABLED` comma macros, `COUNT_LSMS`, and `MAX_LSM_COUNT`.
- Dependencies/integration: gated by `CONFIG_SECURITY`; relies on variadic-argument counting from `linux/args.h`.
- Risks/study notes: the trailing-comma trick is intentional; adding a new LSM requires updating this list or table sizing in `lsm_hooks.h` will drift.
