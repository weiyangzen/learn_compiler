# Research: sources/bpf-next/arch/powerpc/kernel/note.S

Source group: `group-000822-18a65d8d54d8`
Grouped report: `Docs/researches/groups/group-000822-18a65d8d54d8_research.md`

## `sources/bpf-next/arch/powerpc/kernel/note.S`
- Purpose: emits a PowerPC ELF note advertising kernel capabilities to bootloaders/userland.
- Important symbols/config: `PPCCAP_ULTRAVISOR_BIT`, `PPC_CAPABILITIES_BITMAP`, `ELFNOTE(PowerPC, PPC_ELFNOTE_CAPABILITIES, ...)`. `CONFIG_PPC_POWERNV` decides whether bit 0 is set.
- Dependencies: `<linux/elfnote.h>` and `<asm/elfnote.h>` note-building macros.
- Integration role: bakes capability metadata into the kernel image, especially ultravisor-awareness for PowerNV.
- Risks: bitmap is compile-time only; currently visible surface is tiny, so capability evolution likely needs coordinated consumers.
- Study notes: this is build-time binary metadata, not runtime logic.
