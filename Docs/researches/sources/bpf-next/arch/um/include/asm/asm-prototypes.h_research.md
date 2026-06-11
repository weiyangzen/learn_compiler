# Research: sources/bpf-next/arch/um/include/asm/asm-prototypes.h

Source group: `group-000898-25d0d371315e`
Grouped report: `Docs/researches/groups/group-000898-25d0d371315e_research.md`

## `sources/bpf-next/arch/um/include/asm/asm-prototypes.h`
- Purpose: pulls in generic asm prototypes and declares UML/x86-specific extras.
- Important symbols: `cmpxchg8b_emu()` under `CONFIG_UML_X86`.
- Dependencies/integration: shared by low-level assembly/C interfacing.
- Risks/study notes: tiny glue header; behavior depends on subarch files not shown here.
