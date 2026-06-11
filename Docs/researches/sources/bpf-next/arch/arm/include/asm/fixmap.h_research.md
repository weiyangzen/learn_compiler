# Research: sources/bpf-next/arch/arm/include/asm/fixmap.h

Source group: `group-000692-6d084011f515`
Grouped report: `Docs/researches/groups/group-000692-6d084011f515_research.md`

## `sources/bpf-next/arch/arm/include/asm/fixmap.h`
Purpose: fixed-virtual-address layout for ARM. Important content is the fixed address range constants, `enum fixed_addresses` including kmap, early_ioremap, and text-poke slots, fixmap page protections, and `__set_fixmap`/`early_fixmap_init` under MMU builds. Depends on page tables and `asm-generic/fixmap.h`; it underpins early boot mappings, highmem local mappings, and runtime text modification. Risks/study: kmap and early_ioremap intentionally share space, so usage phases must not overlap.
