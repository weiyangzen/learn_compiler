# Research: sources/bpf-next/arch/parisc/include/asm/kgdb.h

Source group: `group-000801-fa8eacded044`
Grouped report: `Docs/researches/groups/group-000801-fa8eacded044_research.md`

## `sources/bpf-next/arch/parisc/include/asm/kgdb.h`
Defines KGDB breakpoint encodings, packet sizing, breakpoint count, and the register dump layout `parisc_gdb_regs`, plus `arch_kgdb_breakpoint()`. This is ABI-facing remote-debug glue; any field/value change affects GDB interoperability.
