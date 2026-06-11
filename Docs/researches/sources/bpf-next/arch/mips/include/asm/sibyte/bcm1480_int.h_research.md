# Research: sources/bpf-next/arch/mips/include/asm/sibyte/bcm1480_int.h

Source group: `group-000782-28e18359cf15`
Grouped report: `Docs/researches/groups/group-000782-28e18359cf15_research.md`

## `sources/bpf-next/arch/mips/include/asm/sibyte/bcm1480_int.h`
- Purpose: interrupt-mapper source numbers, masks, and HT/LDT interrupt-format definitions for Broadcom BCM1480-class systems.
- Key symbols: source IDs `K_BCM1480_INT_*`, mask helpers/macros `M_BCM1480_INT_*`, logical high/low register split helpers, interrupt map targets `K_BCM1480_INT_MAP_*`, and HT interrupt field macros.
- Dependencies/integration/risk: depends on `sb1250_defs.h` bitfield helpers and is used by Sibyte platform interrupt code. Risk is hardware register addressing complexity: 128-bit logical interrupt state is split into paired 64-bit registers with non-obvious high/low address conventions.
