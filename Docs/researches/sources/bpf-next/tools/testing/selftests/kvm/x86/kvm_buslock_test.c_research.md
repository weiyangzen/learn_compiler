# Research: sources/bpf-next/tools/testing/selftests/kvm/x86/kvm_buslock_test.c

Source group: `group-004628-7bc8c2120e95`
Grouped report: `Docs/researches/groups/group-004628-7bc8c2120e95_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/x86/kvm_buslock_test.c`
Verifies `KVM_CAP_X86_BUS_LOCK_EXIT` for both L1 and nested L2 by generating split-cacheline atomic increments on a deliberately misaligned `atomic_t`. The main loop counts `KVM_EXIT_X86_BUS_LOCK` exits, syncs guest memory back, and accounts for Intel trap-like vs AMD fault-like bus-lock exit timing when checking the incremented value. Dependencies are nested SVM/VMX helpers and bus-lock capability enablement. Study note: the placement of `val` across a cache-line boundary is the essential setup detail.
