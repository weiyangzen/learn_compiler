# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dpp/dcn32/dcn32_dpp.c

Source group: `group-001419-8d725c0d9c85`
Grouped report: `Docs/researches/groups/group-001419-8d725c0d9c85_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dpp/dcn32/dcn32_dpp.c`
- Purpose: DCN3.2 specialization that reuses DCN3.0 logic but changes line-buffer partition math and removes DPP-local BLNDGAM, shaper, and 3DLUT blocks.
- Important symbols: `dscl32_calc_lb_num_partitions`, `dcn32_dpp_funcs`, `dcn32_dpp_cap`, `dpp32_construct`, `dscl32_spl_calc_lb_num_partitions`.
- Dependencies: reuses `dpp3_*`, `dpp1_*`, and `dpp2_*` functions from earlier generations; includes `dcn30_cm_common.h`.
- Integration role: provides the constructor/vtable/caps for DCN3.2 DPP instances and switches block ownership away from DPP for some color stages.
- Risks: duplicated partition code for normal vs SPL scaler data; comments say removed blocks live in MPCC but there is no local enforcement beyond NULL function pointers; helper clamps to 32 while caps advertise `max_lb_partitions = 31`.
- Study notes: LB capacity constants (`970`, `1290`, `1170`, `484`) are hardcoded and vary based on 4:2:0 mode and whether scaling is effectively bypassed.
