# Research: sources/bpf-next/tools/testing/selftests/kvm/include/memstress.h

Source group: `group-004624-c88fdef67128`
Grouped report: `Docs/researches/groups/group-004624-c88fdef67128_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/include/memstress.h`
- Purpose: shared interface for memory-stress tests, defining global `memstress_args`, per-vCPU argument records, VM creation/destruction helpers, vCPU thread control, nested-guest support, and dirty-log bitmap helpers.
- Dependencies/integration: sits on `kvm_util.h` and `pthread`; tests use it to synthesize repeatable guest memory churn across many vCPUs/backing types. Risk/study: the API relies on global mutable state (`memstress_args`), which simplifies tests but makes reuse across concurrent scenarios fragile.
