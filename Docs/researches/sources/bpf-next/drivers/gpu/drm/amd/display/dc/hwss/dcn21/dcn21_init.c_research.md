# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dcn21/dcn21_init.c

Source group: `group-001428-29042cce4c85`
Grouped report: `Docs/researches/groups/group-001428-29042cce4c85_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dcn21/dcn21_init.c`
- Purpose: installs the DCN2.1 hardware sequencer by mostly reusing DCN2.0 behavior plus a handful of DCN2.1 overrides.
- Important symbols: public vtable adds `init_sys_ctx`, `optimize_pwr_state`, `exit_optimized_pwr_state`, `set_backlight_level`, `set_abm_immediate_disable`, `set_pipe`, and `is_abm_supported`. Private vtable adds `s0i3_golden_init_wa` and `PLAT_58856_wa`.
- Dependencies/integration: composes implementations from `dce110`, `dcn10`, `dcn20`, and `dcn21`.
- Risks/study notes: this is another feature matrix file. Comparing it to DCN2.0 shows DCN2.1 is mostly evolutionary, especially around power management and ABM.
