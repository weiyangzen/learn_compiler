# Research: sources/bpf-next/arch/sh/include/mach-ecovec24/mach/romimage.h

Source group: `group-000879-2584f21b3bdb`
Grouped report: `Docs/researches/groups/group-000879-2584f21b3bdb_research.md`

## `sources/bpf-next/arch/sh/include/mach-ecovec24/mach/romimage.h`
Board-specific ROM-image header for EcoVec24: assembler path includes a Partner-Jet setup script and cache-transition stub, while C path implements `mmcif_update_progress()` by disabling Hi-Z and lighting LEDs via `HIZCRA`/`PGDR`. It couples boot flow tightly to board wiring and raw MMIO.
