# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/dcn302/dcn302_fpu.c

Source group: `group-001405-52b077ae470b`
Grouped report: `Docs/researches/groups/group-001405-52b077ae470b_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/dcn302/dcn302_fpu.c`
- Purpose: DCN3.02 IP/SOC bounding-box definition and runtime clock-table remapping for DML.
- Important symbols: `dcn3_02_ip` and `dcn3_02_soc` define the baseline model; `dcn302_get_optimal_dcfclk_fclk_for_uclk()` derives bandwidth-limited optimal DCFCLK/FCLK from UCLK; `dcn302_fpu_update_bw_bounding_box()` synthesizes a final DCFCLK/UCLK state table by merging STA DCFCLK targets with runtime UCLK states, then reinitializes DML; `dcn302_fpu_init_soc_bounding_box()` patches a few latency values from BIOS.
- Dependencies: uses `dc`, `clk_bw_params`, BIOS VRAM info, clk manager VCO frequency, and DML entry `dml_init_instance`. Includes `dcn20_fpu.h` but this file itself only updates bounding data.
- Integration role: turns SMU/BIOs/runtime memory-clock data into the `soc.clock_limits[]` that downstream DML validation and register calculators consume.
- Risks: state synthesis is algorithmically dense and bounded by `MAX_NUM_DPM_LVL`/`DC__VOLTAGE_STATES`; overflow/ordering bugs would affect all downstream validation. Only runs when `memclk_mhz` exists in entry 0. Comments show some fields are placeholders (`?`) or TODOs, especially `min_dcfclk`.
- Study notes: key behavior is the merge of fixed DCFCLK STA targets `{694,875,1000,1200}` with per-UCLK optimal DCFCLK values, not a direct copy of the SMU table.
