# Research: sources/bpf-next/arch/sh/include/asm/fixmap.h

Source group: `group-000878-7d2721c32216`
Grouped report: `Docs/researches/groups/group-000878-7d2721c32216_research.md`

## `sources/bpf-next/arch/sh/include/asm/fixmap.h`
- Purpose/key symbols: SH compile-time fixed virtual mapping layout. Defines fixed slots for color-aware coherent mappings (`FIX_CMAP_*`) and optional early `ioremap` slots (`FIX_IOREMAP_*`), plus `FIXADDR_{TOP,SIZE,START}`.
- Dependencies/integration/risks: Depends on page geometry, CPU count, and generic fixmap helpers; used by early MM and `vmalloc` separation. Risk is address-layout fragility: enum ordering and `FIXADDR_START` must stay consistent with mapping users.
