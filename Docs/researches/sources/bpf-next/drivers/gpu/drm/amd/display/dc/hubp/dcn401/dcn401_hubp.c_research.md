# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/hubp/dcn401/dcn401_hubp.c

Source group: `group-001425-57f6994174d6`
Grouped report: `Docs/researches/groups/group-001425-57f6994174d6_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hubp/dcn401/dcn401_hubp.c`
Purpose: Major DCN4.0.1 HUBP implementation with new DML2-driven setup paths, 3D LUT fetch logic, MCACHE/MALL control, custom viewport programming, enhanced cursor positioning, and a partially rewritten surface/tiling path.

Important symbols/configuration: 3D LUT helpers include `hubp401_program_3dlut_fl_addr`, `_dlg_param`, `_enable`, `_get_done`, `_program_3dlut_fl_crossbar`, `_program_3dlut_fl_config`; setup path is split across `hubp401_vready_at_or_After_vsync`, `hubp401_program_requestor`, `hubp401_program_deadline`, `hubp401_setup`, and `hubp401_setup_interdependent`; surface path includes `hubp401_program_surface_flip_and_addr`, `hubp401_clear_tiling`, `hubp401_dcc_control`, `hubp401_program_tiling`, `hubp401_program_size`, `hubp401_program_surface_config`, and `hubp401_set_viewport`; memory hierarchy helpers include `hubp401_update_mall_sel` and `hubp401_program_mcache_id_and_split_coordinate`; runtime helpers include `hubp401_cursor_set_position`, `hubp401_read_state`, and `hubp401_set_unbounded_requesting`. `dcn401_hubp_funcs` switches to `hubp_setup2`/`hubp_setup_interdependent2`, showing an API evolution.

Dependencies/integration: Pulls in DML2 register structures via `dcn401_hubp.h`, reuses some legacy helpers (`hubp2_*`, `hubp3_*`, `hubp31_soft_reset`, `hubp32_*`), and is clearly integrated into a newer scheduler/timing model. It bridges plane state, DML2-produced register sets, and HUBP hardware.

Risks/study notes: This file contains several hand-maintained enum-to-register mappings and multi-address programming sequences where write order matters. `hubp401_read_state` appears to read `DCSURF_PRIMARY_SURFACE_ADDRESS_HIGH` using field name `PRIMARY_SURFACE_ADDRESS`, which is suspicious from the visible code. `hubp401_program_tiling` intentionally ignores most older addr-config fields, so generation assumptions matter.
