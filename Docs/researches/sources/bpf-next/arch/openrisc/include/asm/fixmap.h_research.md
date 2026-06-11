# Research: sources/bpf-next/arch/openrisc/include/asm/fixmap.h

Source group: `group-000799-3d49ea12aab2`
Grouped report: `Docs/researches/groups/group-000799-3d49ea12aab2_research.md`

## `sources/bpf-next/arch/openrisc/include/asm/fixmap.h`
Purpose: fixed virtual-address definitions for OpenRISC. It defines `FIXADDR_TOP`, `enum fixed_addresses` entries for earlycon/text poke, `FIXADDR_SIZE/START`, `FIXMAP_PAGE_IO`, and `__set_fixmap()` prototype. Integration role: special-purpose early/patch mappings; study note: the comment admits uncertainty about reserved top pages.
