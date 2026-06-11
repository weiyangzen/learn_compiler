# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dce/dce_aux.h

Source group: `group-001390-8197f6519b8b`
Grouped report: `Docs/researches/groups/group-001390-8197f6519b8b_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dce/dce_aux.h`
- Purpose: AUX engine register/mask declarations, timeout constants, base/derived engine structs, and transfer API declarations.
- Important symbols/config: `AUX_COMMON_REG_LIST*`, `DCE_AUX_MASK_SH_LIST`, `AUX_TIMEOUT_PERIOD`, `SW_AUX_TIMEOUT_PERIOD_MULTIPLIER`, `struct dce_aux`, `struct aux_engine_dce110`, `struct dce_aux_funcs`.
- Integration role / risks / study notes: header defines the common register-field contract consumed by `dce_aux.c` and ASIC register tables; note the optional `configure_timeout` hook and that `destroy` in `dce_aux_funcs` uses `struct aux_engine **`, not `struct dce_aux **`, so call sites need exact type discipline.
