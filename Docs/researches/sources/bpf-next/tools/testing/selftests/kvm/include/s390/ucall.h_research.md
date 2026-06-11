# Research: sources/bpf-next/tools/testing/selftests/kvm/include/s390/ucall.h

Source group: `group-004624-c88fdef67128`
Grouped report: `Docs/researches/groups/group-004624-c88fdef67128_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/include/s390/ucall.h`
- Purpose: s390 ucall transport definition using `KVM_EXIT_S390_SIEIC`; guest ucalls trigger `diag 0,%0,0x501`.
- Dependencies/integration: integrates with common ucall handling while reusing a diagnose instruction normally associated with breakpoints. Risk/study: `ucall_arch_init()` is intentionally empty; the exit path is entirely instruction-driven.
