# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/dcn30/dcn30_fpu.c

Source group: `group-001403-29480b45140d`
Grouped report: `Docs/researches/groups/group-001403-29480b45140d_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/dcn30/dcn30_fpu.c`

Purpose: DCN3.0 floating-point/bandwidth support code that seeds DML IP/SoC models, translates DC runtime state into DML pipe/writeback inputs, computes watermarks/DLG-related clocking context, and patches bounding-box values from firmware/BIOS.

Important symbols/configuration:
- Global model data:
  - `dcn3_0_ip`: static DCN3.0 IP capabilities. Includes DET/ROB sizes, DPTE/PDE capacities, line buffer sizes, scaling limits, clock-delay subtotals, DCC support, cursor limits, ODM capability, etc.
  - `dcn3_0_soc`: SoC bounding box. Encodes latency/bandwidth assumptions, clock limits, DRAM/FCLK relationships, bus widths, page sizes, and normal-percent caps.
- `dcn30_fpu_populate_dml_writeback_from_context()`: maps per-stream `writeback_info` into DML `pipes[].dout.wb`, choosing the worst-case writeback DISPCLK when multiple writebacks target one plane.
- `dcn30_fpu_set_mcif_arb_params()`: programs MCIF watermarks from DML writeback urgent and pstate values.
- `dcn30_fpu_update_soc_for_wm_a()`: refreshes DML SoC latency fields from watermark table set A.
- `dcn30_fpu_calculate_wm_and_dlg()`: central orchestration. Chooses pstate strategy, handles FW-based MCLK switching fallback, computes watermark sets B/C/A, updates per-pipe clocks, applies a DRAM-speed workaround, then calls `dcn20_calculate_dlg_params()`.
- `dcn30_fpu_update_bw_bounding_box()`: rewrites per-state clocks into `dcn3_0_soc` and reinitializes DML instances with `dml_init_instance`.
- `dcn30_find_dummy_latency_index_for_fw_based_mclk_switch()`: searches dummy pstate latency table for the lowest value allowing FW-based vblank-stretch switching.
- `dcn3_fpu_build_wm_range_table()`: seeds watermark tables A/C/D and dummy pstate entries.
- `patch_dcn30_soc_bounding_box()`: patches latency values from BIOS `bp_soc_bb_info`.

Dependencies:
- Includes display core/resource/clock headers plus DML and DCN20/DCN30 resource headers.
- Relies on many external DML/DC routines: `dml30_CalculateWriteBackDISPCLK`, `get_wm_*`, `get_fraction_of_urgent_bandwidth*`, `get_dispclk_calculated`, `get_dppclk_calculated`, `dcn20_calculate_dlg_params`, `dcn30_internal_validate_bw`, and firmware/BIOS accessors.
- Uses runtime state from `struct dc`, `struct dc_state`, `resource_context`, and stream/plane/writeback objects.

Integration role:
- Bridges kernel DC state and the DML math engine for DCN3.0.
- Supplies the platform model (`dcn3_0_ip`, `dcn3_0_soc`) and updates it from actual system data before recalculating bandwidth, watermarks, and eventually DLG programming inputs.

Risks:
- Many values are hard-coded platform assumptions or marked uncertain with `?`; incorrect tuning directly affects watermark safety margins.
- Global mutable structs `dcn3_0_ip` and `dcn3_0_soc` are patched at runtime, so ordering matters and reuse across contexts must be understood.
- `dcn30_fpu_calculate_wm_and_dlg()` has complex stateful control flow around unsupported pstate, FW-based switching, and context revalidation; subtle regressions can come from restoring or not restoring altered latency values.
- Several workarounds are explicit: worst-case multi-writeback collapse, NV24/FPO DRAM-speed restriction, set D temporarily mirroring set A, and “better underflows than crashes” fallback in dummy latency search.

Study notes:
- Treat this file as policy/orchestration, not low-level formula derivation. The actual DLG register math is delegated downstream.
- The most important reading order is: global IP/SoC structs -> watermark table builder -> bounding-box update -> `dcn30_fpu_calculate_wm_and_dlg()`.
- Watch how clock/latency assumptions are rewritten multiple times for different watermark sets before being restored.
