# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/mpc/dcn42/dcn42_mpc.c

Source group: `group-001437-859b10dbc8bf`
Grouped report: `Docs/researches/groups/group-001437-859b10dbc8bf_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/mpc/dcn42/dcn42_mpc.c`
- Purpose: DCN4.2 implementation layer. It customizes MPCC blending precision and adds RMCM-specific shaper/3DLUT/fast-load programming while inheriting most DCN4.01/DCN3.2 LUT and gamut-remap behavior.
- Important symbols/configuration:
  - `mpc42_init_mpcc` raises default `global_alpha`/`global_gain` from 8-bit-like `0xff` to `0xfff`, matching `MPCC_CONTROL2` use.
  - `mpc42_update_blending` programs `MPCC_CONTROL` plus `MPCC_CONTROL2` (`MPCC_GLOBAL_ALPHA`, `MPCC_GLOBAL_GAIN`) and updates cached `mpcc->blnd_cfg`.
  - RMCM power/LUT programming: `mpc42_power_on_rmcm_shaper_3dlut`, `mpc42_configure_rmcm_shaper_lut`, `mpc42_program_rmcm_shaper_luta/b_settings`, `mpc42_program_rmcm_shaper_lut`.
  - Fast-load and RMCM control: `mpc42_enable_3dlut_fl`, `mpc42_update_3dlut_fast_load_select`, `mpc42_program_rmcm_lut_read_write_control`, `mpc42_program_lut_mode`, `mpc42_program_rmcm_3dlut_size`, `mpc42_program_rmcm_3dlut_fast_load_bias_scale`, `mpc42_program_rmcm_bit_depth`, `mpc42_set_fl_config`.
  - `dcn42_mpc_funcs` keeps most inherited DCN4.01/DCN3.2 hooks, but adds a populated `.rmcm` subtable.
- Dependencies: includes `dcn42_mpc.h`, reuses `mpc401_*`, `mpc32_*`, `mpc3_*`, and `mpc1_*` helpers, plus standard register/matrix/conversion infrastructure.
- Integration role: this is a specialization layer for newer hardware blocks (`RMCM`) rather than a full rewrite of MPC behavior. It exposes a second programmable color path alongside the existing MCM flow.
- Risks:
  - Power-disconnect semantics differ from earlier code: some `*_MEM_PWR_DIS` fields use `0` for power-on and `1/3` for off, so sequencing is hardware-specific and easy to misuse.
  - Several comments imply current limitations or placeholders, such as always routing fast load through MPC 0.
  - `mpc42_set_fl_config` hardcodes multi-step sequencing with many register writes but no rollback path.
  - Only `mpcc_inst < 2` gets RMCM state dumped in `mpc42_read_mpcc_state`, so later instances may be intentionally unsupported or omitted.
- Study notes:
  - This file is the clearest sign that DCN4.2 adds a distinct RMCM pipeline, not just more fields on existing MCM blocks.
  - Compare `mpc42_update_blending` with earlier `mpc2_update_blending`: DCN4.2 introduces wider global alpha/gain programming through `MPCC_CONTROL2`.
