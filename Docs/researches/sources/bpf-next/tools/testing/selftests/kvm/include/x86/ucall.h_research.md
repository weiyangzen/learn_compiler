# Research: sources/bpf-next/tools/testing/selftests/kvm/include/x86/ucall.h

Source group: `group-004624-c88fdef67128`
Grouped report: `Docs/researches/groups/group-004624-c88fdef67128_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/include/x86/ucall.h`
- Purpose: x86 ucall arch shim that only defines `UCALL_EXIT_REASON = KVM_EXIT_IO` and an empty `ucall_arch_init()`.
- Dependencies/integration: plugs x86 into the common ucall framework; the actual x86 transport implementation is not visible in this header. Risk/study: this file is intentionally minimal, so transport behavior must be traced in non-header code.
