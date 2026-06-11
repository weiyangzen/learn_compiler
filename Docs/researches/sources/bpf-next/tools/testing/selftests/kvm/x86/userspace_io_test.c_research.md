# Research: sources/bpf-next/tools/testing/selftests/kvm/x86/userspace_io_test.c

Source group: `group-004629-59af38d97cf1`
Grouped report: `Docs/researches/groups/group-004629-59af38d97cf1_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/x86/userspace_io_test.c`
Purpose: checks that KVM safely handles userspace modification of the `rep insb` count on I/O exits without overflowing or exploding. Important symbols: `guest_ins_port80()`, the special `count == 2` and `count == 3` cases, and the host loop that rewrites `regs.rcx` and fills `run->io.data_offset` with `0xaa`. Dependencies/integration: standard KVM I/O exit path via `KVM_EXIT_IO`, plus direct register get/set around exits. Risks/study notes: the test knowingly abuses KVM’s internal batching behavior and says so; it is about robustness, not guaranteeing architecturally meaningful I/O semantics after userspace count tampering.
