# Research: sources/bpf-next/arch/arc/include/asm/linkage.h

Source group: `group-000681-c75cdfa34ecb`
Grouped report: `Docs/researches/groups/group-000681-c75cdfa34ecb_research.md`

## `sources/bpf-next/arch/arc/include/asm/linkage.h`
Assembly linkage helpers. It defines `ST2/LD2` dual-register save/load macros that collapse to `std/ldd` when LL64 exists, ICCM/DCCM section-placement macros, and `ENTRY_CFI`/`END_CFI` wrappers for symbol definitions with unwind metadata. Integration role is shared assembly ergonomics. Risk: these macros encode ABI assumptions about pair layout and section placement.
