# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/mpc/dcn401/dcn401_mpc.c

Source group: `group-001437-859b10dbc8bf`
Grouped report: `Docs/researches/groups/group-001437-859b10dbc8bf_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/mpc/dcn401/dcn401_mpc.c`
- Purpose: DCN4.01 MPC implementation layer. It keeps DCN3.2’s per-MPCC LUT machinery, adds richer gamut remap placement, movable CM control, 3DLUT fast-load support, and generic LUT population/mode/read-write APIs.
- Important symbols/configuration:
  - Fast-load controls: `mpc401_update_3dlut_fast_load_select`, `mpc401_get_3dlut_fast_load_status`.
  - Movable CM placement: `mpc401_set_movable_cm_location` writes before/after selection.
  - Generic LUT staging: `mpc401_populate_lut` handles `MCM_LUT_1DLUT`, `MCM_LUT_SHAPER`, and `MCM_LUT_3DLUT` by reusing `mpc32_*` helpers and selecting bank A/B explicitly.
  - Mode/control split: `mpc401_program_lut_mode` and `mpc401_program_lut_read_write_control` separate content population from activation.
  - Expanded gamut remap: `mpc_program_gamut_remap`, `mpc401_set_gamut_remap`, `mpc_read_gamut_remap`, `mpc401_get_gamut_remap` support three blocks: OGAM remap plus first/second MCM remap.
  - `mpc401_get_lut_mode` reports enable state and active bank for shaper/1DLUT/3DLUT.
- Dependencies: pulls in `dcn401_mpc.h`, `dcn10_cm_common.h`, conversion helpers, `mpc.h`, and reuses `mpc32_*`, `mpc3_*`, and `mpc1_*` functions through the function table.
- Integration role: this generation turns the LUT/color pipeline into a more generic programmable subsystem, with explicit APIs for staging, enabling, bank selection, and fast loading.
- Risks:
  - `mpc401_program_lut_read_write_control` calls `mpc32_configure_post1dlut(mpc, lut_bank_a, mpcc_id)`; based on the visible signature, the second parameter should be `mpcc_id`, so this looks like an argument-order bug.
  - `mpc401_populate_lut` aliases both `lut1d` and `lut_shaper` to `params->pwl`; callers must know the union contract exactly.
  - Gamut-remap programming duplicates similar code three times, increasing mismatch risk.
  - Recovery remains debug-break oriented rather than defensive.
- Study notes:
  - The split between “populate” and “program mode” suggests hardware/driver workflows that preload inactive banks, then flip modes later.
  - This file is the clearest view of the generation’s higher-level MPC API surface.
