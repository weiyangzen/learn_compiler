# Research: sources/bpf-next/arch/arm64/mm/gcs.c

Source group: `group-000742-05cf079dd9b4`
Grouped report: `Docs/researches/groups/group-000742-05cf079dd9b4_research.md`

## `sources/bpf-next/arch/arm64/mm/gcs.c`
Guarded Control Stack support: allocation for clone/thread setup, `map_shadow_stack` syscall, EL0 mode programming, freeing, and prctl-style get/set/lock status operations. Dependencies are GCS sysregs/helpers, shadow-stack VM support, RLIMIT_STACK sizing, and user-copy helpers for cap tokens. Risks are feature gating, one-way enablement/locking semantics, and careful token placement/order requirements; study with the GCS-specific fault handling in `fault.c`.
