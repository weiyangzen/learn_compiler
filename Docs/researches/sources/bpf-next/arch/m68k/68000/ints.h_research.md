# Research: sources/bpf-next/arch/m68k/68000/ints.h

Source group: `group-000753-96d83a49e49c`
Grouped report: `Docs/researches/groups/group-000753-96d83a49e49c_research.md`

## `sources/bpf-next/arch/m68k/68000/ints.h`
- Purpose: minimal shared declaration for the 68000 interrupt dispatcher.
- Important symbols: forward declaration of `struct pt_regs` and `asmlinkage void process_int(int vec, struct pt_regs *fp);`.
- Dependencies/integration: included by `ints.c`; the signature matches the assembly interrupt stubs in `entry.S`.
- Risks/study notes: tiny header, but the calling convention is ABI-sensitive because assembly pushes arguments manually.
