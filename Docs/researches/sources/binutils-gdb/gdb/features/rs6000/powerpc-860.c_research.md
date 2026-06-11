# Research: sources/binutils-gdb/gdb/features/rs6000/powerpc-860.c

Source group: `group-000305-ccfdecd00687`
Grouped report: `Docs/researches/groups/group-000305-ccfdecd00687_research.md`

## `sources/binutils-gdb/gdb/features/rs6000/powerpc-860.c`
Generated 32-bit PowerPC 860/850 description; it combines core, FPU, OEA, and a large `860` feature with embedded-controller, cache, and MMU/debug registers, stored in `tdesc_powerpc_860`. Important symbols are the long custom SPR list from `eie` through `md_dbram1`, all 32-bit. Integration role is embedded-target register exposure; risk is sheer register volume and naming density, which makes off-by-one regnum mistakes hard to spot.
