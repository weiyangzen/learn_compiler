# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/mpc/dcn20/dcn20_mpc.h

Source group: `group-001437-859b10dbc8bf`
Grouped report: `Docs/researches/groups/group-001437-859b10dbc8bf_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/mpc/dcn20/dcn20_mpc.h`
- Purpose: DCN2.0 MPC interface/header. It declares the DCN2 register map, shift/mask metadata, device wrapper struct, and public entry points for blending, denorm, CSC, output gamma, idle checks, and OGAM LUT power.
- Important symbols/configuration:
  - `TO_DCN20_MPC` casts base `struct mpc` to the DCN2 wrapper.
  - `MPC_REG_LIST_DCN2_0`, `MPC_OUT_MUX_REG_LIST_DCN2_0`, `MPC_DBG_REG_LIST_DCN2_0` enumerate hardware registers for MPCC, output CSC/denorm, and debug access.
  - `MPC_REG_VARIABLE_LIST_DCN2_0` materializes those registers as arrays indexed by `MAX_MPCC` or `MAX_OPP`.
  - `MPC_COMMON_MASK_SH_LIST_DCN2_0` and `MPC_REG_FIELD_LIST_DCN2_0` define field-level ABI for register helpers.
  - `MPC_OCSC_TEST_DEBUG_DATA_STATUS_IDX` documents the debug index used to read current OCSC mode.
  - `struct dcn20_mpc` extends `struct mpc` with `num_mpcc`, in-use mask, and register metadata pointers.
- Dependencies: builds directly on `dcn10/dcn10_mpc.h` macros and base types; visible APIs depend on `dc_context`, `mpcc_blnd_cfg`, `pwl_params`, color depth/space enums, and `mpc_denorm_clamp`.
- Integration role: this is the data-definition layer that lets later `.c` code program DCN2 MPC hardware through generic `REG_*` helpers without hardcoding raw addresses in implementation code.
- Risks:
  - Register/field lists are macro-heavy and easy to desynchronize from silicon tables.
  - Many fields are defined only once but implicitly reused per-channel or per-instance by helper code.
  - Array sizing relies on `MAX_MPCC`/`MAX_OPP`; misuse in callers would be unchecked here.
- Study notes: treat this header as the baseline schema. DCN3/3.2/4.x headers visibly extend these OGAM, CSC, power, RMU, and shaper definitions rather than replacing the model.
