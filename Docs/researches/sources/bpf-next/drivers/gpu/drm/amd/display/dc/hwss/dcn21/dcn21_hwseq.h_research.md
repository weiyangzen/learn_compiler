# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dcn21/dcn21_hwseq.h

Source group: `group-001428-29042cce4c85`
Grouped report: `Docs/researches/groups/group-001428-29042cce4c85_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dcn21/dcn21_hwseq.h`
- Purpose: declares DCN2.1 hwseq-specific helpers, mostly around system context and ABM/power-state handling.
- Important symbols: `dcn21_init_sys_ctx`, `dcn21_s0i3_golden_init_wa`, `dcn21_optimize_pwr_state`, `dcn21_exit_optimized_pwr_state`, `dcn21_PLAT_58856_wa`, ABM functions, and `dcn21_is_abm_supported`.
- Dependencies/integration: shared through hwseq vtable assignments in `dcn21_init.c`.
- Risks/study notes: function list itself highlights the main DCN2.1 deltas: power state optimization and panel/ABM control.
