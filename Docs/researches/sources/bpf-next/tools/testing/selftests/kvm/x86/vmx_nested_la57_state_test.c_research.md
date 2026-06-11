# Research: sources/bpf-next/tools/testing/selftests/kvm/x86/vmx_nested_la57_state_test.c

Source group: `group-004629-59af38d97cf1`
Grouped report: `Docs/researches/groups/group-004629-59af38d97cf1_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/x86/vmx_nested_la57_state_test.c`
Purpose: regression test for saving/restoring nested VMX state when L1 uses 5-level paging but L2 is configured with 4-level paging. Important symbols: `LA57_GS_BASE`, `l1_guest_code()` rewriting `GUEST_CR3` and clearing `GUEST_CR4.LA57`, and the host save/restore cycle triggered while L2 is active. Dependencies/integration: requires VMX, LA57, and `KVM_CAP_NESTED_STATE`; uses direct access to L1’s PML5 table by mapping `vm->mmu.pgd`. Risks/study notes: the core edge case is canonical-address interpretation across differing LA57 settings; the test is narrowly targeted at nested-state restoration correctness.
