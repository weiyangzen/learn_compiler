# Research: sources/binutils-gdb/sim/ppc/hw_htab.c

Source group: `group-000638-cc2c80eeabe3`
Grouped report: `Docs/researches/groups/group-000638-cc2c80eeabe3_research.md`

## `sources/binutils-gdb/sim/ppc/hw_htab.c`
- Purpose/integration: pseudo-devices `htab` and `pte` that prebuild a PowerPC hash page table, optionally claim physical memory, and optionally map/load binaries via BFD.
- Important symbols/risks/study notes: `htab_decode_hash_table`, `htab_map_page`, `htab_map_region`, `htab_map_binary`, and `htab_init_data_callback` are the core flow; it depends on `device_dma_*`, Open Firmware memory claiming, and BFD section iteration. Risks: code is explicitly 32-bit only, hash/PTE encoding is architecture-sensitive, binary loading ignores ELF LMAs in some cases, and overlap handling for text/data segments is heuristic.
