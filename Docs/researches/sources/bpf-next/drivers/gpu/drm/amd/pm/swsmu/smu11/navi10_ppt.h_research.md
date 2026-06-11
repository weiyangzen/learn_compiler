# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/smu11/navi10_ppt.h

Source group: `group-001602-fd73aa1e8370`
Grouped report: `Docs/researches/groups/group-001602-fd73aa1e8370_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/smu11/navi10_ppt.h`

Purpose: small header for Navi10-family tuning constants and the setup entry point.

Important symbols/configuration:
- Defines peak and profiling clocks used by `navi10_populate_umd_state_clk`: `NAVI10_PEAK_SCLK_*`, `NAVI10_UMD_PSTATE_PROFILING_*`, `NAVI14_*`, `NAVI12_UMD_PSTATE_PEAK_GFXCLK`.
- `NAVI10_VOLTAGE_SCALE` is the voltage-unit conversion factor used when printing/storing OD VDDC curve values.
- Exports `navi10_set_ppt_funcs(struct smu_context *smu)`; this is the only visible integration hook.

Dependencies/integration role:
- Included by `navi10_ppt.c`; constants there feed UMD pstate policy and OD voltage formatting.
- No structs or inline helpers here, so ABI impact is mostly numeric policy values.

Risks:
- These are hard-coded SKU/family values; if stale or mismatched to firmware expectations, UMD “standard/peak” states or OD display conversions become inaccurate.
- The header does not document units beyond naming; readers must infer MHz and scaled millivolts from use sites.

Study notes:
- Treat this as policy data, not framework code.
- Cross-reference every constant with `navi10_populate_umd_state_clk` and OD code to understand where userspace-visible frequencies originate.
