# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/hubp/dcn10/dcn10_hubp.c

Source group: `group-001424-2f8fc7a53c29`
Grouped report: `Docs/researches/groups/group-001424-2f8fc7a53c29_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hubp/dcn10/dcn10_hubp.c`
- Purpose: baseline DCN1.0 HUBP implementation that programs surface addresses, tiling, DCC, requestor/deadline registers, VM apertures, cursor state, blanking, and readback; `dcn10_hubp_construct` binds this logic into `hubp_funcs`.
- Important symbols: `hubp1_program_surface_flip_and_addr`, `hubp1_program_surface_config`, `hubp1_program_requestor`, `hubp1_program_deadline`, `hubp1_read_state[_common]`, cursor helpers, and `dcn10_hubp_funcs`. Register access is abstracted through `REG_*`/`REG_SET`/`REG_UPDATE` macros plus `hubp_regs`/`hubp_shift`/`hubp_mask`.
- Dependencies/integration: consumes shared display-model structs (`_vcs_dpi_display_*`), plane/tile/DCC/cursor types from the DC layer, and low-level helpers from `dm_services.h`, `dce_calcs.h`, `reg_helper.h`, `basics/conversion.h`. This is the reusable core later DCN generations selectively inherit.
- Risks/study notes: heavy reliance on write ordering and exact register encodings; several paths silently `break` on zero addresses; format handling is table-like and easy to desync from hardware definitions; `hubp1_is_flip_pending` uses both `SURFACE_FLIP_PENDING` and earliest-in-use address comparison, so pending-flip behavior is not just a single status bit.
