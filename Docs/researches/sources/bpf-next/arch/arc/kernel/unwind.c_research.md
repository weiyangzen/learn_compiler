# Research: sources/bpf-next/arch/arc/kernel/unwind.c

Source group: `group-000682-89e8886bfc52`
Grouped report: `Docs/researches/groups/group-000682-89e8886bfc52_research.md`

## `sources/bpf-next/arch/arc/kernel/unwind.c`
This is the full ARC DWARF2 unwinder implementation, including unwind-table registration for the kernel and modules, `.eh_frame` header synthesis, CIE/FDE parsing, LEB128 decoding, CFA rule execution, and frame-state application in `arc_unwind()`. It depends on linker-provided unwind sections, module lifecycle hooks, and kernel/user memory access helpers. Integration role is foundational for stack traces, perf callchains, and module unwind metadata. Risks are high: malformed unwind data or parser mistakes can break debugging or crash unwinding paths; the code is dense and very stateful.
