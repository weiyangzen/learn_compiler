# Research: sources/bpf-next/arch/sh/kernel/traps_32.c

Source group: `group-000883-6d54a3331d84`
Grouped report: `Docs/researches/groups/group-000883-6d54a3331d84_research.md`

## `sources/bpf-next/arch/sh/kernel/traps_32.c`
- Purpose: 32-bit SH exception-side implementation for unaligned accesses, reserved/illegal instructions, FPU emulation hooks, and trap-vector installation.
- Important symbols: `handle_unaligned_ins()` emulates many SH load/store forms; `handle_unaligned_access()` also handles branch-delay-slot cases and updates `pc`/`pr`; `do_address_error()` chooses user SIGBUS/fixup vs kernel emulation/death; `trap_init()` installs per-vector handlers.
- Dependencies/integration: uses `mem_access` wrappers to switch between user and nofault-kernel copies, perf events for alignment faults, `do_fpu_inst()` from math emulation, DSP enable-on-demand, kprobe illegal-slot handling, and exception-vector helpers.
- Risks/study notes: branch/delay-slot logic is architecture-specific and easy to regress; comments note 16/32-bit mixed instruction streams are unsupported; user/kernel behavior is policy-driven through unaligned-fixup infrastructure.
