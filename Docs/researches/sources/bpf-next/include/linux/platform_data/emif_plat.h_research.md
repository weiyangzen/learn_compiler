# Research: sources/bpf-next/include/linux/platform_data/emif_plat.h

Source group: `group-003800-aa2db1d5cd44`
Grouped report: `Docs/researches/groups/group-003800-aa2db1d5cd44_research.md`

## `sources/bpf-next/include/linux/platform_data/emif_plat.h`
- TI EMIF platform-data header for DDR/LPDDR configuration.
- Important symbols: low-power mode and capability macros, `struct ddr_device_info`, `struct emif_custom_configs`, and `struct emif_platform_data` with device info, timing tables, min-tCK data, custom policies, and EMIF/PHY revision IDs.
- Dependencies: external LPDDR timing structs are referenced but not defined here.
- Integration role: board/SoC code passes memory-device characteristics and policy knobs to the EMIF driver so it can program timings and low-power behavior.
- Risks/study notes: timing/configuration correctness depends on out-of-file structures and datasheet-derived values; this header only defines the transport. The mask-driven `custom_configs` model means unset fields must be ignored by consumers.
