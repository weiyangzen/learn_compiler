# Research: sources/bpf-next/arch/x86/entry/entry_fred.c

Source group: `group-000906-6d6cd1bf233f`
Grouped report: `Docs/researches/groups/group-000906-6d6cd1bf233f_research.md`

## `sources/bpf-next/arch/x86/entry/entry_fred.c`
- Purpose and key symbols: high-level FRED event dispatcher; decodes `regs->fred_ss.type/vector` and routes to syscall, software interrupt, external interrupt, NMI, and hardware exception handlers via `fred_other`, `fred_intx`, `fred_extint`, `fred_hwexc`, `fred_swexc`, `fred_entry_from_user`, and `fred_entry_from_kernel`.
- Dependencies, integration, risks, study notes: depends on generic trap/syscall handlers (`do_syscall_64`, `do_fast_syscall_32`, `exc_*`, `common_interrupt`) plus a mutable `sysvec_table` built by `fred_install_sysvec`/`fred_complete_exception_setup`; notable risks are bad-type handling path severity, need to sanitize vector indexes with `array_index_nospec`, and split user/kernel semantics for event types.
