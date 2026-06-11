# Research: sources/bpf-next/arch/powerpc/kvm/timing.h

Source group: `group-000833-3d6c4ed4d6a9`
Grouped report: `Docs/researches/groups/group-000833-3d6c4ed4d6a9_research.md`

## `sources/bpf-next/arch/powerpc/kvm/timing.h`
Header gate for exit-timing support: real declarations under `CONFIG_KVM_EXIT_TIMING`, no-op stubs otherwise, plus inline wrappers for exit-type tagging and stat accounting. `kvmppc_account_exit_stat()` is intentionally compile-time constrained via `BUILD_BUG_ON(!__builtin_constant_p(type))`, so callers must pass a constant exit code. Integration-wise it bridges fast-path exit sites with both timing collection and `vcpu->stat` counters; study the switch cases because only listed exit types are counted here.
