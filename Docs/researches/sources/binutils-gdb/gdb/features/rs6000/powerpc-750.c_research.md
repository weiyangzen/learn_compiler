# Research: sources/binutils-gdb/gdb/features/rs6000/powerpc-750.c

Source group: `group-000305-ccfdecd00687`
Grouped report: `Docs/researches/groups/group-000305-ccfdecd00687_research.md`

## `sources/binutils-gdb/gdb/features/rs6000/powerpc-750.c`
Generated 32-bit 750/740 description; after core, FPU, and OEA it adds feature `750` with HID, user and supervisor PMU, cache, and thermal registers, published via `tdesc_powerpc_750`. Important detail is sparse numbering in the custom block: `iabr` is 121 and `ummcr0` starts at 124, so some regnums are intentionally unused. Integration role is model-specific SPR coverage for 750-class chips; risk is assuming contiguous numbering or forgetting that XML can override numbering like `regnum="124"`.
