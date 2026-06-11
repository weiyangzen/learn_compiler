# Research: sources/bpf-next/arch/mips/include/asm/traps.h

Source group: `group-000785-4bbae454bc98`
Grouped report: `Docs/researches/groups/group-000785-4bbae454bc98_research.md`

## `sources/bpf-next/arch/mips/include/asm/traps.h`
- Central declaration header for trap/exception handling callbacks, board exception setup hooks, NMI notifier registration, and core trap entry points.
- Important symbols: `MIPS_BE_*` backend statuses, board hook function pointers, `reserve_exception_space`, `VECTORSPACING`, `nmi_notifier(...)`, and many `do_*` handlers (`do_page_fault`, `do_fpe`, `do_reserved`, etc.).
- Risks/study notes: this is the public contract between board code, low-level vectors, and C trap handlers; signatures and exported vector symbols are ABI-like inside the arch port.
