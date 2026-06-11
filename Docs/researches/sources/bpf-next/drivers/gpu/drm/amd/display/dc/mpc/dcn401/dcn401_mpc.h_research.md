# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/mpc/dcn401/dcn401_mpc.h

Source group: `group-001437-859b10dbc8bf`
Grouped report: `Docs/researches/groups/group-001437-859b10dbc8bf_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/mpc/dcn401/dcn401_mpc.h`
- Purpose: DCN4.01 register-description header. It extends the DCN3.2 schema with two extra MCM gamut-remap blocks and 3DLUT fast-load select/status registers, then declares the new control APIs.
- Important symbols/configuration:
  - `MPC_REG_VARIABLE_LIST_DCN4_01` layers first/second MCM gamut remap register banks and fast-load registers on top of `MPC_REG_VARIABLE_LIST_DCN3_0` and `MPC_REG_VARIABLE_LIST_DCN32`.
  - `MPC_COMMON_MASK_SH_LIST_DCN4_01` defines fields for all extra remap coefficients and fast-load status bits.
  - `MPC_REG_LIST_DCN4_01_RI` adds the concrete register-address list for those blocks.
  - `MPC_REG_FIELD_LIST_DCN4_01` defines corresponding shift/mask fields.
  - `struct dcn401_mpc_registers` adds `MPCC_CONTROL2[MAX_MPCC]`, which later DCN4.2 blending code uses.
- Dependencies: includes `dcn30/dcn30_mpc.h` and `dcn32/dcn32_mpc.h`; depends on all prior MPC field/type machinery.
- Integration role: supplies the data layout needed by `dcn401_mpc.c` and by later generations that inherit DCN4.x features, especially extended gamut-remap and fast-load support.
- Risks:
  - Macro bodies include trailing semicolons in reused list expansions; that pattern works here but is fragile.
  - The header duplicates one prototype: `mpc401_update_3dlut_fast_load_select` appears twice.
  - As with prior generations, huge register/field macros are difficult to audit for omissions.
- Study notes:
  - The new remap blocks are the main architectural addition here; the rest is largely schema carry-forward from DCN3.2.
  - `MPCC_CONTROL2` is declared here but consumed later, not in `dcn401_mpc.c` itself.
