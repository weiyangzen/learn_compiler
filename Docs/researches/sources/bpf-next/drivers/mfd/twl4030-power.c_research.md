# Research: sources/bpf-next/drivers/mfd/twl4030-power.c

Source group: `group-002296-93dc5b7ee173`
Grouped report: `Docs/researches/groups/group-002296-93dc5b7ee173_research.md`

## `sources/bpf-next/drivers/mfd/twl4030-power.c`
- Purpose: TWL4030 power-sequencing/configuration driver, handling PM master script loading, resource remap programming, and optional system power-off hookup.
- Important symbols/config: script-writing helpers (`twl4030_write_script_*`), sequence config helpers (`twl4030_config_*_sequence`), resource programming via `twl4030_configure_resource()`, and exported `twl4030_remove_script()`. DT match data bundles canned OMAP3 reset/idle scripts and resource configs.
- Dependencies: TWL parent I2C helpers, platform/DT `struct twl4030_power_data`, machine-specific checks (`machine_is_omap_3430sdp()`, `machine_is_omap_ldp()`), global `pm_power_off`.
- Integration role: unlocks PM master protected registers, loads/patches scripts into PM memory, configures resource groups/types/remap states, and if requested installs `twl4030_power_off()` as the system poweroff callback.
- Risks: heavy reliance on hard-coded PM script addresses and resource tables; uses global `pm_power_off`; some policy still depends on machine-specific quirks in this source; misordered scripts are warned about because they can cause boot failure.
- Study notes: read this as a PMIC microcode loader plus static policy translator from board data/DT into PM master scripts and resource remap registers.
