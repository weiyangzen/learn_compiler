# Research: sources/bpf-next/tools/testing/selftests/kvm/x86/debug_regs.c

Source group: `group-004628-7bc8c2120e95`
Grouped report: `Docs/researches/groups/group-004628-7bc8c2120e95_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/x86/debug_regs.c`
Functional test for `KVM_CAP_SET_GUEST_DEBUG`, covering software breakpoints, hardware instruction/data breakpoints, single-step with `KVM_GUESTDBG_BLOCKIRQ`, and `DR7.GD`/`DR6.BD`. `guest_code()` lays down labeled asm sites (`sw_bp`, `hw_bp`, `write_data`, `ss_start`, `bd_start`), and host code repeatedly programs `struct kvm_guest_debug`, runs, and checks `KVM_EXIT_DEBUG` metadata. Depends on APIC for injecting a pending interrupt during single-step and on exact instruction lengths in `ss_size[]`. Main risk is brittleness around instruction sizing and CPU-specific debug semantics, but the explicit RIP/DR6 expectations make it a strong ABI test.
