# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/mpc/dcn42/dcn42_mpc.h

Source group: `group-001438-808a52c61547`
Grouped report: `Docs/researches/groups/group-001438-808a52c61547_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/mpc/dcn42/dcn42_mpc.h`
- Purpose: DCN4.2 MPC header that defines the register description layer and public API for MPCC/MPC programming, especially RMCM shaper/3DLUT/gamut-remap support.
- Important symbols: `TO_DCN42_MPC`, `MPC_COMMON_MASK_SH_LIST_DCN42`, `MPC_RMCM_REG_LIST_DCN42`, `MPC_REG_LIST_DCN42`, `MPC_REG_FIELD_LIST_DCN42`, `MPC_REG_VARIABLE_LIST_DCN42`; structs `dcn42_mpc_shift`, `dcn42_mpc_mask`, `dcn42_mpc_registers`, `dcn42_mpc`; APIs like `dcn42_mpc_construct`, `mpc42_init_mpcc`, `mpc42_program_rmcm_*`, `mpc42_update_blending`, `mpc42_read_mpcc_state`.
- Dependencies: builds on `dcn401/dcn401_mpc.h` and inherited `struct mpc`; exposed APIs depend on display color/LUT types such as `pwl_result_data`, `pwl_params`, `mcm_lut_params`, `dc_cm_lut_size`, `mpcc_state`, `mpcc_blnd_cfg`.
- Integration role: this is the ASIC-specific schema that lets generic register helpers map DCN4.2 register addresses, masks, and shifts into the runtime MPC object used by display pipe composition code.
- Risks: very high manual-maintenance surface; a bad `SF`/`SRII` entry silently programs the wrong register field. `MPC_RMCM_REG_LIST_DCN42` contains a visible `TODO` about missing 3DLUT regs, so feature coverage may be incomplete. The large per-`MAX_MPCC` arrays also make structural mismatches easy to miss.
- Study notes: read this as data-model infrastructure, not behavior. The actionable logic will be in the matching `.c` file; this header mostly tells you what hardware features DCN4.2 added over DCN4.01.
