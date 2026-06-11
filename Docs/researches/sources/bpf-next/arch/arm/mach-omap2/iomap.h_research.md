# Research: sources/bpf-next/arch/arm/mach-omap2/iomap.h

Source group: `group-000703-4e8c2b48a664`
Grouped report: `Docs/researches/groups/group-000703-4e8c2b48a664_research.md`

## `sources/bpf-next/arch/arm/mach-omap2/iomap.h`
- Purpose: virtual/physical mapping macros and region constants for OMAP2/3/4/5/AM33xx/DRA7 IO spaces.
- Important symbols: `OMAP2_L3_IO_ADDRESS`, `OMAP2_L4_IO_ADDRESS`, `AM33XX_L4_WK_IO_ADDRESS`, and per-region `*_PHYS`, `*_VIRT`, `*_SIZE` macros.
- Integration role: used pervasively for static iotable mappings and direct early physical-to-virtual register access.
- Risks/study notes: comments show some mappings intentionally over-allocate to section size; address-space assumptions are architecture-specific and predate full DT dynamic mapping.
