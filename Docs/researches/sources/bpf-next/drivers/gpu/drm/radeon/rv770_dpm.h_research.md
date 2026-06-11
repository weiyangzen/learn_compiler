# Research: sources/bpf-next/drivers/gpu/drm/radeon/rv770_dpm.h

Source group: `group-001795-1e902dcba635`
Grouped report: `Docs/researches/groups/group-001795-1e902dcba635_research.md`

## `sources/bpf-next/drivers/gpu/drm/radeon/rv770_dpm.h`
Defines the RV7xx dynamic power management data model and the chip-family-facing function surface. It collects clock register snapshots (`rv770_clock_registers`, `rv730_clock_registers`, `r7xx_clock_registers`), voltage table entries (`vddc_table_entry`), runtime power-management state (`rv7xx_power_info`), and per-power-state/per-level descriptions (`rv7xx_pl`, `rv7xx_ps`).

Important symbols/configuration:
- `rv7xx_power_info` is the central per-device state blob: feature flags (`mem_gddr5`, `pcie_gen2`, `voltage_control`, `dynamic_ss`, `thermal_protection`, `ulps`, etc.), cached register values, voltage masks/tables, thresholds, tuning knobs, SMC offsets, and an embedded `RV770_SMC_STATETABLE`.
- Defaults/macros such as `RV770_RLP_DFLT`, `RV770_VRC_DFLT`, `RV770_DEFAULT_VCLK_FREQ`, `RV770_DEFAULT_DCLK_FREQ` encode firmware/programming defaults that other code will push into hardware/SMC state.
- Prototypes are grouped by ASIC family (`rv730_*`, `rv740_*`, `rv770_*`, `r7xx_*`) and span SCLK/MCLK population, ACPI/boot state population, DPM lifecycle, voltage/thermal/PCIe controls, firmware upload, and SMC interaction.

Dependencies and integration role:
- Includes `radeon.h` for core driver types/enums (`struct radeon_device`, `struct radeon_ps`, PCIe/DPM enums).
- Includes `rv770_smc.h` because host-side DPM state embeds SMC table/layout types.
- Serves as the bridge between Radeon power-state policy and the SMC firmware-facing structures/functions.

Risks and study notes:
- `MAX_NO_VREG_STEPS` is defined here and also in `rv770_smc.h`; duplicated size constants can drift.
- Several comments mention broader family applicability (`eg+ only`, `si+ only`) even though this header is RV7xx-focused; verify call sites before assuming field use on all chips.
- The split between `high/medium/low` performance levels and the embedded SMC table is key to understanding later population/programming code.
