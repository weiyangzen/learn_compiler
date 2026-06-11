# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/dcn303/dcn303_fpu.c

Source group: `group-001405-52b077ae470b`
Grouped report: `Docs/researches/groups/group-001405-52b077ae470b_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/dcn303/dcn303_fpu.c`
- Purpose: DCN3.03 variant of the runtime bounding-box update logic, closely related to DCN302 but with different IP/SOC defaults and one extra low-bandwidth handling case.
- Important symbols: `dcn3_03_ip`, `dcn3_03_soc`, `dcn303_get_optimal_dcfclk_fclk_for_uclk()`, `dcn303_fpu_update_bw_bounding_box()`, and `dcn303_fpu_init_soc_bounding_box()`.
- Dependencies: same pattern as DCN302: clock table, BIOS VRAM channel info, DML init, and generic DC infrastructure.
- Integration role: supplies DCN303-specific DML limits and derives the effective `soc.clock_limits[]` from runtime clocks for later validation/timing calculation.
- Risks: nearly duplicated logic from DCN302 means bug fixes can diverge. The special case in optimal-UCLK selection exists because all optimal DCFCLKs may fall below the smallest STA target; that indicates fragile assumptions about memory bandwidth ranges. Another DCN303-only tweak forces `dcfclk/fabricclk=100` for some low-memory states when `num_chans <= 4`, which is policy-heavy and easy to miss.
- Study notes: the main difference from DCN302 is not structure but the DCN303-specific fallback behavior for very low bandwidth parts and `odm_combine_4to1_supported = false`.
