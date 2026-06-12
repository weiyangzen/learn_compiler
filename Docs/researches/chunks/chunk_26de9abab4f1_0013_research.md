# Chunk Research: chunk_26de9abab4f1_0013

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_2_sh_mask.h`
Line range: 30084-32552

## Scope

This chunk is part of the generated DCN 3.1.2 register shift/mask header for AMD display hardware. It contains preprocessor constants only: `#define` entries for field shifts and bit masks, grouped by register comments and address-block comments. There are no C functions, structs, enums, runtime branches, or storage definitions in this range.

The slice starts in the tail of the `dce_dc_optc_otg0_dispdec` block, immediately after the first half of `OTG0_OTG_DRR_TIMING_INT_STATUS`. It then covers the full `dce_dc_optc_otg1_dispdec` and `dce_dc_optc_otg2_dispdec` address blocks, and most of `dce_dc_optc_otg3_dispdec`, ending at the first four macros for `OTG3_OTG_DRR_CONTROL`. The next line after the chunk continues the `OTG3` tail with `OTG3_OTG_M_CONST_DTO0`, `OTG3_OTG_M_CONST_DTO1`, request/DSC/pipe-update/spare registers, then moves into the `dce_dc_optc_optc_misc_dispdec` block.

Visible counts in this chunk:

- 2,141 `#define` constants.
- 320 register groups.
- 46 visible `OTG0_*` tail constants.
- 706 `OTG1_*` constants.
- 706 `OTG2_*` constants.
- 683 `OTG3_*` constants.

## API Surface

The exported API is the macro namespace consumed by DC display register helpers:

- `<REGISTER>__<FIELD>__SHIFT` gives the bit position of a hardware register field.
- `<REGISTER>__<FIELD>_MASK` gives the already-shifted field mask.
- Register names are instance-qualified, for example `OTG1_OTG_H_TOTAL`, `OTG2_OTG_CRC_CNTL`, and `OTG3_OTG_GLOBAL_SYNC_STATUS`.

The chunk provides field metadata for output timing generator instances 0-3, especially:

- Timing geometry: `OTG*_OTG_H_TOTAL`, `OTG*_OTG_H_BLANK_START_END`, `OTG*_OTG_H_SYNC_A`, `OTG*_OTG_V_TOTAL`, `OTG*_OTG_V_TOTAL_MIN`, `OTG*_OTG_V_TOTAL_MAX`, `OTG*_OTG_V_TOTAL_MID`, `OTG*_OTG_V_BLANK_START_END`, `OTG*_OTG_V_SYNC_A`.
- Timing control and dynamic refresh: `OTG*_OTG_H_TIMING_CNTL`, `OTG*_OTG_V_TOTAL_CONTROL`, `OTG*_OTG_V_TOTAL_INT_STATUS`, `OTG*_OTG_DRR_TIMING_INT_STATUS`, `OTG*_OTG_DRR_V_TOTAL_REACH_RANGE`, `OTG*_OTG_DRR_V_TOTAL_CHANGE`, `OTG*_OTG_DRR_TRIGGER_WINDOW`, `OTG*_OTG_DRR_CONTROL`.
- Triggering and forced counters: `OTG*_OTG_TRIGA_CNTL`, `OTG*_OTG_TRIGB_CNTL`, manual trigger registers, `OTG*_OTG_FORCE_COUNT_NOW_CNTL`, `OTG*_OTG_COUNT_CONTROL`, `OTG*_OTG_COUNT_RESET`.
- Output control and status: `OTG*_OTG_CONTROL`, `OTG*_OTG_STATUS`, `OTG*_OTG_STATUS_POSITION`, frame/VF/HV count status, nominal vertical position, master enable, update lock, double-buffer control, and pipe-update status.
- Interrupt placement and enable/status: `OTG*_OTG_INTERRUPT_CONTROL`, `OTG*_OTG_VERTICAL_INTERRUPT0_*`, `OTG*_OTG_VERTICAL_INTERRUPT1_*`, `OTG*_OTG_VERTICAL_INTERRUPT2_*`, `OTG*_OTG_GLOBAL_SYNC_STATUS`.
- CRC capture: `OTG*_OTG_CRC_CNTL`, `OTG*_OTG_CRC_CNTL2`, CRC window controls, CRC data registers, and CRC signal masks.
- Stereo and 3D: `OTG*_OTG_STEREO_STATUS`, `OTG*_OTG_STEREO_CONTROL`, `OTG*_OTG_STEREO_FORCE_NEXT_EYE`, `OTG*_OTG_3D_STRUCTURE_CONTROL`.
- Global sync/update-locking: `OTG*_OTG_VSTARTUP_PARAM`, `OTG*_OTG_VUPDATE_PARAM`, `OTG*_OTG_VREADY_PARAM`, `OTG*_OTG_MASTER_UPDATE_LOCK`, `OTG*_OTG_GSL_CONTROL`, `OTG*_OTG_GSL_WINDOW_X`, `OTG*_OTG_GSL_WINDOW_Y`, `OTG*_OTG_VUPDATE_KEEPOUT`, `OTG*_OTG_GLOBAL_CONTROL0` through `OTG*_OTG_GLOBAL_CONTROL4`.
- Display stream compression and miscellaneous tail registers: `OTG*_OTG_DSC_START_POSITION`, `OTG*_OTG_REQUEST_CONTROL`, `OTG*_OTG_M_CONST_DTO0`, `OTG*_OTG_M_CONST_DTO1`, and spare register groups where visible.

The constants are included by DCN 3.1 code through `dcn/dcn_3_1_2_sh_mask.h`. Observed include sites include:

- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn31/dcn31_resource.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn31/irq_service_dcn31.c`
- `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn31.c`

The main visible consumer pattern is the resource initializer in `dcn31_resource.c`, where `OPTC_COMMON_MASK_SH_LIST_DCN3_1(__SHIFT)` and `OPTC_COMMON_MASK_SH_LIST_DCN3_1(_MASK)` populate `struct dcn_optc_shift` and `struct dcn_optc_mask`. Those list macros come from `display/dc/optc/dcn31/dcn31_optc.h` and expand through the `SF(register, field, suffix)` helper to these generated names.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is declarative:

1. Complete the visible tail of the `OTG0` dynamic refresh and pipe-update/spare definitions.
2. Declare all visible `OTG1` shift/mask constants in register order.
3. Declare all visible `OTG2` shift/mask constants in the same register order and mostly the same field layout as `OTG1`.
4. Begin `OTG3` and proceed through timing, status, interrupt, CRC, global sync, and DRR registers.
5. Stop mid-`OTG3_OTG_DRR_CONTROL`.

At compile time, register-helper macros use token concatenation to select these definitions. Runtime display control code then reads/writes hardware registers using compiled tables of register addresses, shifts, and masks. A missing or incorrect definition here would normally surface as a build failure if the name is absent, or as incorrect hardware bit manipulation if the name exists but the value is wrong.

## State and Data Model

The chunk models hardware state layout, not software-owned state. Each pair of shift and mask macros describes how to encode or decode a field inside a memory-mapped display controller register.

Common field-width patterns visible in the chunk:

- 15-bit timing coordinates and totals use masks such as `0x00007FFFL` or upper-half variants such as `0x7FFF0000L`.
- 10-bit or 16-bit update-window offsets use masks such as `0x000003FFL`, `0x0000FFFFL`, and combined high-field masks.
- Single-bit enables/status/clear fields use one-hot masks, often at bit 0, 4, 8, 12, 16, or 31 depending on register semantics.
- Full-width DTO, readback, CRC data, and spare fields use `0xFFFFFFFFL`.

The repeated `OTG1`, `OTG2`, and `OTG3` blocks encode per-instance display pipeline state. Driver code treats these as separate hardware instances, while the field names remain structurally parallel so the same OPTC code can operate on multiple timing generators by indexing register tables.

## Dependencies

This chunk depends on the surrounding generated register-header contract:

- Include guard and license are defined near the top of the file, outside this chunk.
- Address offsets and base-index macros live in `dcn_3_1_2_offset.h`; this chunk only supplies field-level shifts and masks.
- The `reg_helper.h` macros and display resource code use `FD_SHIFT`, `FD_MASK`, `SF`, `SRI`, and related token-pasting helpers to combine offset and mask/shift definitions.
- `dcn31_optc.h` defines the OPTC register and field lists that select a subset of these macros for `struct dcn_optc_registers`, `struct dcn_optc_shift`, and `struct dcn_optc_mask`.
- IRQ handling in `irq_service_dcn31.c` depends on corresponding interrupt register definitions and source IDs, with this header supplying the field-level mask/shift values for DCN 3.1.2.
- DMUB support in `dmub_dcn31.c` includes the same generated header for DMUB register field access, although the OTG fields in this chunk are primarily display/OPTC-oriented.

## Risks

- Because this is generated hardware metadata, semantic correctness depends on the ASIC register database. A typo in a mask or shift can compile cleanly while causing writes to target the wrong hardware bits.
- The chunk boundary cuts through `OTG0_OTG_DRR_TIMING_INT_STATUS` at the start and `OTG3_OTG_DRR_CONTROL` at the end. Any per-register audit must combine adjacent chunks before declaring those registers complete.
- The repeated per-instance blocks invite copy/paste or generator skew. `OTG1`, `OTG2`, and `OTG3` are expected to be mostly parallel, so one-off value differences should be checked against hardware specification rather than normalized manually.
- Field naming must remain aligned with list macros in `dcn31_optc.h`. Removing or renaming a generated macro breaks token-pasted table initialization; changing only the value can introduce runtime display timing, interrupt, CRC, vblank, DRR, or update-lock bugs.
- Some field names overlap with logical concepts used by higher-level display code, such as vblank/vupdate, master update lock, GSL, CRC, stereo, and dynamic refresh rate. Mismatched masks in those areas are likely to create subtle mode-setting or interrupt-timing failures rather than local compile errors.

## Unresolved Cross-Chunk References

- The chunk starts after the first `OTG0_OTG_DRR_TIMING_INT_STATUS` field declarations. The earlier part of that register, along with the complete `OTG0` timing/control/CRC/global-sync block, must be read from the previous chunk.
- The chunk ends before the rest of `OTG3` tail registers: `OTG3_OTG_M_CONST_DTO0`, `OTG3_OTG_M_CONST_DTO1`, `OTG3_OTG_REQUEST_CONTROL`, `OTG3_OTG_DSC_START_POSITION`, `OTG3_OTG_PIPE_UPDATE_STATUS`, and `OTG3_OTG_SPARE_REGISTER` continue in the following lines.
- The following chunk also begins the `dce_dc_optc_optc_misc_dispdec` block, including `DWB_SOURCE_SELECT`, which is referenced by the DCN 3.1 OPTC register list and is adjacent to this OTG series.
- The macro list that maps all this data into runtime tables is outside this source file, chiefly in `display/dc/optc/dcn31/dcn31_optc.h` and `display/dc/resource/dcn31/dcn31_resource.c`; this chunk alone cannot determine which fields are actively used by each runtime path.
- Address offsets for the same registers are not present here and must be paired from `dcn_3_1_2_offset.h` for a complete register-access map.
