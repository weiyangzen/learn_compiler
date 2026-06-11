# Research: sources/bpf-next/arch/m68k/include/asm/idprom.h

Source group: `group-000760-5e17a3562d65`
Grouped report: `Docs/researches/groups/group-000760-5e17a3562d65_research.md`

## `sources/bpf-next/arch/m68k/include/asm/idprom.h`
Purpose: defines the Sun-style IDPROM layout and init entrypoints. Important symbols are `struct idprom`, global pointer `idprom`, `idprom_init()`, and `SUN3_IDPROM_BASE`. Dependencies are `<linux/types.h>` and consumers that parse machine type, MAC address, serial, and checksum from this packed layout. Risks/study notes: the 24-bit bitfield `id_sernum:24` is ABI/layout-sensitive, especially across compiler/endianness assumptions.
