# Research: sources/bpf-next/tools/testing/selftests/kvm/x86/vmx_invalid_nested_guest_state.c

Source group: `group-004629-59af38d97cf1`
Grouped report: `Docs/researches/groups/group-004629-59af38d97cf1_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/x86/vmx_invalid_nested_guest_state.c`
Purpose: tests invalid nested VMX guest state by corrupting L2 TR state after an L2 exit to userspace and expecting a triple-fault path back to L1. Important symbols: `ARBITRARY_IO_PORT`, `l2_guest_code()` forcing an I/O exit, `l1_guest_code()` verifying unrestricted guest is off and later expecting `EXIT_REASON_TRIPLE_FAULT`, and host-side `sregs.tr.unusable = 1`. Dependencies/integration: VMX nested helpers plus direct `KVM_SET_SREGS` after an L2-originated exit. Risks/study notes: the setup is intentionally dependent on selftests’ default 64-bit boot path not requiring unrestricted guest.
