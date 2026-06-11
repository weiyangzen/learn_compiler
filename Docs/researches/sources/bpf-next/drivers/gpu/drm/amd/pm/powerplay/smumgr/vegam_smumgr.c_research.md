# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/smumgr/vegam_smumgr.c

Source group: `group-001597-bc3fd4696467`
Grouped report: `Docs/researches/groups/group-001597-bc3fd4696467_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/smumgr/vegam_smumgr.c`
- Purpose: large SMU75/Vega M PowerPlay backend similar to Tonga, but with AI-style clock-divider programming, AVFS population, BIF-SCLK handling, and SMU75-specific DPM table layout.
- Important symbols/config: `vegam_power_tune_data_set_array`, `Range_Table`, startup paths, `vegam_get_sclk_range_table`, `vegam_calculate_sclk_params`, AVFS/clock-stretcher helpers, `vegam_init_smc_table`, and `vegam_smu_funcs`.
- Dependencies/integration: relies on SMU7-era helpers (`smu7_*`), AtomBIOS divider/fuse/AVFS APIs, CGS register access, `SMU75_*` ABI structs, and PowerPlay tables under `smu7_hwmgr`/`phm_ppt_v1_information`.
- Risks/study notes: very heavy use of packed voltages, magic tuning constants, and endianness conversion. `vegam_get_dependency_volt_by_clk()` treats `SMU_VoltageLevel` as a packed integer bitfield, so structure/ABI assumptions are stricter than in Tonga. `vegam_thermal_setup_fan_table()` intentionally disables microcode fan control rather than programming a table. Study it as “Tonga pattern + AVFS + different PLL programming model.”
