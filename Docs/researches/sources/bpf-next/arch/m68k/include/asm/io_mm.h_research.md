# Research: sources/bpf-next/arch/m68k/include/asm/io_mm.h

Source group: `group-000760-5e17a3562d65`
Grouped report: `Docs/researches/groups/group-000760-5e17a3562d65_research.md`

## `sources/bpf-next/arch/m68k/include/asm/io_mm.h`
Purpose: MMU/ISA-oriented I/O mapping layer for m68k, with per-platform ISA bridge translation for Q40, Amiga PCMCIA, and Atari ROM ISA. Important symbols include bridge base macros, `ISA_TYPE`/`ISA_SEX`, translation helpers `isa_itb/itw/itl` and `isa_mtb/mtw`, the full `isa_in*/out*` family, ROM-ISA variants, and the final remapping of generic names like `inb`, `readb`, `writel`. Dependencies are `raw_io.h`, `virtconvert.h`, `kmap.h`, and many `CONFIG_*` platform knobs. Risks/study notes: heavy macro indirection, endian-sensitive paths, and dual-definition logic for ROM ISA vs regular ISA make this header a major integration hotspot.
