# Research: sources/binutils-gdb/sim/ppc/registers.h

Source group: `group-000640-94977860359f`
Grouped report: `Docs/researches/groups/group-000640-94977860359f_research.md`

## `sources/binutils-gdb/sim/ppc/registers.h`
Defines the simulator’s architectural register model: scalar types, CR/FPSCR/MSR/XER bit constants, the full `registers` struct, `register_types`, and convenience macros like `GPR`, `LR`, `CTR`, `MSR`. It is a central ABI/header contract shared by instruction semantics, debugger register access, and VM synchronization, with optional Altivec/E500 extensions compiled in by macros.
