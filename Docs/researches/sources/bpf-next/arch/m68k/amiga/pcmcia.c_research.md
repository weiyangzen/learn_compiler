# Research: sources/bpf-next/arch/m68k/amiga/pcmcia.c

Source group: `group-000753-96d83a49e49c`
Grouped report: `Docs/researches/groups/group-000753-96d83a49e49c_research.md`

## `sources/bpf-next/arch/m68k/amiga/pcmcia.c`
- Purpose: low-level PCMCIA helper routines for Amiga Gayle-based systems.
- Important symbols: `pcmcia_reset()`, `pcmcia_copy_tuple()`, voltage/speed setters, and write-enable toggles; `cfg_byte` caches Gayle configuration bits.
- Dependencies: Gayle register definitions from `asm/amigayle.h` and PCMCIA constants from `asm/amipcmcia.h`.
- Integration role: exported helpers for higher-level PCMCIA/Card Services code or drivers that need tuple reads and socket control.
- Risks/study notes: tuple walking assumes attribute-memory layout with bytes on every other address. Reset is a busy-wait on `jiffies`. Comments note tuple reads may trigger write IRQ side effects.
