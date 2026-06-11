# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/optc/dcn31/dcn31_optc.c

Source group: `group-001439-c1674472b379`
Grouped report: `Docs/researches/groups/group-001439-c1674472b379_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/optc/dcn31/dcn31_optc.c`
- Purpose: DCN3.1 timing-generator/OPTC implementation for CRTC enable/disable, ODM combine setup, DRR programming, and detailed state readback.
- Important symbols: `optc31_set_odm_combine()`, `optc31_enable_crtc()`, `optc31_disable_crtc()`, `optc31_immediate_disable_crtc()`, `optc31_set_drr()`, `optc31_read_otg_state()`, `optc31_read_reg_state()`, `dcn31_tg_funcs`, `dcn31_timing_generator_init()`.
- Dependencies: reuses older helpers from `optc1/2/3` families, register access macros from `reg_helper.h`, and `struct optc` register/mask/shift tables from the header path.
- Integration role: installs a DCN3.1-specific `timing_generator_funcs` vtable; later generations reuse its DRR/state-dump helpers.
- Risks/study notes: ODM memory selection is hand-coded with an “assume less than 6 pipes” comment; DRR uses `-1` encoded totals and magic trigger bit `(1 << 1)` for `TRIGA`; disable paths differ between normal and diagnostic environments; `read_reg_state()` is a large snapshot helper useful for postmortem/debug rather than steady-state logic.
