# Research: sources/bpf-next/arch/x86/entry/entry_64.S

Source group: `group-000906-6d6cd1bf233f`
Grouped report: `Docs/researches/groups/group-000906-6d6cd1bf233f_research.md`

## `sources/bpf-next/arch/x86/entry/entry_64.S`
- Purpose and key symbols: core 64-bit x86 entry/exit assembly for syscalls, exceptions, interrupts, context switch, fork return, NMI, and mitigation helpers; major entry points/macros are `entry_SYSCALL_64`, `__switch_to_asm`, `ret_from_fork_asm`, `idtentry*`, `paranoid_entry/paranoid_exit`, `error_entry/error_return`, `asm_exc_nmi`, `asm_load_gs_index`, and `clear_bhb_loop`.
- Dependencies, integration, risks, study notes: tightly coupled to `struct pt_regs`/TSS/per-CPU offsets, C handlers like `do_syscall_64`, `ret_from_fork`, `exc_nmi`, and generated IDT stubs from `<asm/idtentry.h>`; heavy `ALTERNATIVE` use for `XENPV`, `PTI`, `FRED`, `FSGSBASE`, `ESPFIX64`, `AMD_MEM_ENCRYPT`; correctness depends on exact stack layout, GS/CR3 ordering, unwind hints, and SYSRET-vs-IRET eligibility checks.
