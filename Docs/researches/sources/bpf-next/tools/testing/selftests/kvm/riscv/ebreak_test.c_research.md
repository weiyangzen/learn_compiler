# Research: sources/bpf-next/tools/testing/selftests/kvm/riscv/ebreak_test.c

Source group: `group-004626-f8a382f24716`
Grouped report: `Docs/researches/groups/group-004626-f8a382f24716_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/riscv/ebreak_test.c`
- Purpose: verifies RISC-V `ebreak` behavior with and without `KVM_GUESTDBG_ENABLE`: first breakpoint should exit to userspace, second should be handled by the guest exception handler.
- Important symbols/config: inline guest labels `sw_bp_1`/`sw_bp_2`, shared `sw_bp_addr`, `guest_breakpoint_handler()` advancing `regs->epc` by 4, `vcpu_guest_debug_set()`, and host assertions on `KVM_EXIT_DEBUG` plus final `UCALL_DONE`.
- Dependencies/integration/risk/study notes: depends on RISC-V vector tables, guest debug capability, and predictable 4-byte `ebreak` encoding via `.option norvc`. Risk is ISA/ABI sensitivity: the test deliberately disables compressed instructions so EPC increments remain fixed. Study as a compact example of mixing userspace debug exits with guest-resident exception handling.
