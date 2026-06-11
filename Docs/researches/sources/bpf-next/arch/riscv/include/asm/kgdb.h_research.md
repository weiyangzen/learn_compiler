# Research: sources/bpf-next/arch/riscv/include/asm/kgdb.h

Source group: `group-000856-6476007dc9a6`
Grouped report: `Docs/researches/groups/group-000856-6476007dc9a6_research.md`

## `sources/bpf-next/arch/riscv/include/asm/kgdb.h`
Defines the RISC-V KGDB register ABI: register count, offsets, breakpoint size, buffer sizing, register names, and exposed stub feature string. It is tightly coupled to debugger tooling and `gdb_xml.h`; adding registers requires bumping `DBG_MAX_REG_NUM` and keeping XML/offset tables consistent.
