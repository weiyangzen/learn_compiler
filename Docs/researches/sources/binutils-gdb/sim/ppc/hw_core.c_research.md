# Research: sources/binutils-gdb/sim/ppc/hw_core.c

Source group: `group-000638-cc2c80eeabe3`
Grouped report: `Docs/researches/groups/group-000638-cc2c80eeabe3_research.md`

## `sources/binutils-gdb/sim/ppc/hw_core.c`
- Purpose/integration: root “core” device that maps device-tree attachment and DMA requests onto the underlying `core` memory object.
- Important symbols/risks/study notes: `hw_core_init_address_callback`, `hw_core_attach_address_callback`, and DMA callbacks delegate to `core_*` and `core_map_*`; only address space `0` is accepted. This is infrastructure glue, so failures here affect all downstream memory/device mapping.
