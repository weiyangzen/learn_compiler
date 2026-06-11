# Research: sources/bpf-next/arch/um/include/asm/kasan.h

Source group: `group-000898-25d0d371315e`
Grouped report: `Docs/researches/groups/group-000898-25d0d371315e_research.md`

## `sources/bpf-next/arch/um/include/asm/kasan.h`
- Purpose: KASAN shadow layout definitions for UML.
- Important symbols: `KASAN_SHADOW_OFFSET`, `KASAN_SHADOW_SIZE`, `KASAN_SHADOW_START/END`, `kasan_init()`.
- Dependencies/integration: only supports `CONFIG_X86_64` here.
- Risks/study notes: 32-bit UML is explicitly unsupported by this header.
