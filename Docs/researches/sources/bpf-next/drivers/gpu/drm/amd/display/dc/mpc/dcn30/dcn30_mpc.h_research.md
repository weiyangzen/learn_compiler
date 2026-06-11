# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/mpc/dcn30/dcn30_mpc.h

Source group: `group-001437-859b10dbc8bf`
Grouped report: `Docs/researches/groups/group-001437-859b10dbc8bf_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/mpc/dcn30/dcn30_mpc.h`
- Purpose: DCN3.0 MPC register-description header. It extends the DCN2 schema with DWB muxes, gamut remap, OGAM control/LUT control, RMU shaper/3DLUT registers, and function declarations.
- Important symbols/configuration:
  - `MAX_RMU 3` sets header-side capacity for RMU-backed arrays.
  - `SRII_MPC_RMU` customizes register-address generation for `3DLUT_*` RMU names.
  - `MPC_REG_LIST_DCN3_0`, `MPC_OUT_MUX_REG_LIST_DCN3_0`, `MPC_RMU_GLOBAL_REG_LIST_DCN3AG`, `MPC_RMU_REG_LIST_DCN3AG`, `MPC_DWB_MUX_REG_LIST_DCN3_0` define the new hardware blocks.
  - `MPC_REG_VARIABLE_LIST_DCN3_0` expands the register struct with RMU, gamut remap, OGAM control, and DWB state.
  - `MPC_REG_VARIABLE_LIST_DCN32` and related field lists are also declared here, preparing the shared register struct for later DCN3.2 code.
  - Multiple mask/shift list variants (`DCN3_0`, `DCN30`, `DCN303`) reflect silicon/field layout differences across close derivatives.
  - `struct dcn30_mpc` adds `num_rmu` to the DCN2 shape.
- Dependencies: extends `dcn20/dcn20_mpc.h`; relies on preexisting macro families like `SRII`, `SF`, `MPC_COMMON_*`, and base types from the display core.
- Integration role: central hardware schema for both `dcn30_mpc.c` and later headers/c-files. It is effectively the ABI between generation-specific code and generic register helper macros.
- Risks:
  - The header mixes DCN3.0 and DCN3.2 definitions in one shared type set, which increases coupling.
  - Alternate mask lists with commented-out fields suggest known per-ASIC inconsistencies.
  - `MAX_RMU` is 3, but implementation code often only handles RMU 0/1 explicitly.
- Study notes:
  - Read this together with `dcn30_mpc.c`; every `REG(...)` access in the C file resolves into members declared here.
  - The `DCN32` additions in this file explain why `dcn32_mpc.c` can reuse the `dcn30_mpc_*` struct types.
