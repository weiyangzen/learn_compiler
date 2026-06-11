# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/dcn301/dcn301_fpu.c

Source group: `group-001405-52b077ae470b`
Grouped report: `Docs/researches/groups/group-001405-52b077ae470b_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/dcn301/dcn301_fpu.c`
- Purpose: DCN3.01 FPU-side bandwidth model setup. It defines DCN3.01 IP/SOC bounding boxes, watermark tables, updates DML bounding data from SMU/clock tables, and computes watermarks plus DLG inputs.
- Important symbols: global `dcn3_01_ip` and `dcn3_01_soc` are the baseline DML configuration tables; `ddr4_wm_table` and `lpddr5_wm_table` provide canned watermark latencies; `calculate_wm_set_for_vlevel()` temporarily patches SOC latency fields and queries DML `get_wm_*`; `dcn301_fpu_update_bw_bounding_box()` maps runtime clock tables into `dcn3_01_soc`; `dcn301_fpu_calculate_wm_and_dlg()` fills watermark sets A-D, updates per-pipe dispclk/dppclk, then calls `dcn20_calculate_dlg_params`.
- Dependencies: includes resource and clk-manager headers plus `dcn20_fpu.h`; depends on kernel/DC structs (`dc`, `dc_state`, `clk_bw_params`) and DML helper APIs like `dml_init_instance`, `get_dispclk_calculated`, and `get_dppclk_calculated`.
- Integration role: this is the SoC policy layer above the generic DML calculators. It chooses effective IP/SOC parameters for DCN301, then invokes generic DML routines to produce clocks/watermarks/register timing.
- Risks: `dcn3_01_ip` and `dcn3_01_soc` are mutable globals, so updates are process-global. The comment says only pipe 0 voltage/clock fields are read for some calculations, which is a hidden convention. Watermark computation temporarily mutates `dml->soc` fields and restores only `dram_clock_change_latency_us`, not the other latency fields, so correctness depends on later overwrites or copy semantics. Many values are spreadsheet-derived constants.
- Study notes: compare this file against `dcn31_fpu.c` to see the evolution from fixed DDR tables and direct WM set construction toward newer SoC update flows.
