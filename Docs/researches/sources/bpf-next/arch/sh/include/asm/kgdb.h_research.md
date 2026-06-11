# Research: sources/bpf-next/arch/sh/include/asm/kgdb.h

Source group: `group-000878-7d2721c32216`
Grouped report: `Docs/researches/groups/group-000878-7d2721c32216_research.md`

## `sources/bpf-next/arch/sh/include/asm/kgdb.h`
- Purpose/key symbols: SH KGDB register numbering, breakpoint opcode (`trapa #0x3c`), register byte counts, breakpoint size, buffer limits, and cache-flush safety policy.
- Dependencies/integration/risks: Integrates ptrace register layout with remote GDB protocol expectations. Risk is ABI lock-in: register numbering and `NUMREGBYTES` must remain consistent for debugger interoperability.
