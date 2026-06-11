# Research: sources/bpf-next/include/linux/omap-gpmc.h

Source group: `group-003794-6514b2114d5b`
Grouped report: `Docs/researches/groups/group-003794-6514b2114d5b_research.md`

## `sources/bpf-next/include/linux/omap-gpmc.h`
- OMAP GPMC controller public definitions for NAND/OneNAND/timing setup.
- Important symbols/config: `GPMC_CONFIG_WP`, IRQ-domain constants, `struct gpmc_nand_ops`, `struct gpmc_onenand_info`, `gpmc_omap_get_nand_ops()`, `gpmc_omap_onenand_set_timings()`, timing/programming helpers, CS request/free, and DT settings readout. Provider availability depends on `CONFIG_OMAP_GPMC`.
- Dependencies/integration: depends on `platform_data/gpmc-omap.h` types and on DT for `gpmc_read_settings_dt()`. This is the controller-facing interface consumed by memory-device drivers and platform setup code.
- Risks/study notes: timing/programming helpers expose direct hardware configuration knobs; wrong values are board-specific failure territory. The header itself lacks include guards around the file body start, so it assumes inclusion discipline from surrounding build context.
