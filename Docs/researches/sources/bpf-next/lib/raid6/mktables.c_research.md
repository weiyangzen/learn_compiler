# Research: sources/bpf-next/lib/raid6/mktables.c

Source group: `group-003980-9c5de18ae23e`
Grouped report: `Docs/researches/groups/group-003980-9c5de18ae23e_research.md`

## `sources/bpf-next/lib/raid6/mktables.c`
- Host-side code generator that prints C definitions for RAID6 finite-field lookup tables: `raid6_gfmul`, `raid6_vgfmul`, `raid6_gfexp`, `raid6_gflog`, `raid6_gfinv`, and `raid6_gfexi`.
- Core helpers are `gfmul()` and `gfpow()`, using the standard RAID6 polynomial reduction with `0x1d`. Study note: many recovery backends depend on the 32-byte `raid6_vgfmul` layout for nibble-shuffle lookups.
