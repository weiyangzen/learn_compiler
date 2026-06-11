# Research: sources/bpf-next/arch/mips/include/asm/extable.h

Source group: `group-000772-1c7e2ee8a077`
Grouped report: `Docs/researches/groups/group-000772-1c7e2ee8a077_research.md`

## `sources/bpf-next/arch/mips/include/asm/extable.h`
- Purpose: MIPS exception-table entry layout and fixup entrypoint.
- Important symbols/config: `struct exception_table_entry { insn, nextinsn; }`, `fixup_exception()`.
- Dependencies/integration/risk: integration point for fault fixups in assembly and copy-to/from-user style code. Entry layout is architecture-specific and must match table emitters.
