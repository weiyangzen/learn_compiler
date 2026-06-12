# Chunk Research: chunk_c4364fd413bc_0011

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_0_0_sh_mask.h`
Line range: 24920-27395

## Scope

This chunk is a generated AMD DCN 2.0 register shift/mask header segment for MPC MPCC output gamma (`MPCC_OGAM`) registers. It starts at the tail of `MPCC_OGAM0_MPCC_OGAM_RAMB_REGION_32_33`, covers the full generated mask/shift blocks for `MPCC_OGAM1` through `MPCC_OGAM5`, and ends inside the `MPCC_OGAM6` RAM B region table at `MPCC_OGAM_RAMB_REGION_20_21`.

The content is declarative preprocessor data only. It defines `#define` constants for bit shifts and masks; it has no C functions, structs, runtime branches, or direct register I/O.

## APIs And Data Defined

- The chunk contributes register-field constants named like `MPCC_OGAM<n>_<register>__<field>__SHIFT` and `MPCC_OGAM<n>_<register>__<field>_MASK`.
- Address blocks covered are `dce_dc_mpc_mpcc_ogam1_dispdec` through `dce_dc_mpc_mpcc_ogam6_dispdec`, plus the final few definitions from the preceding `MPCC_OGAM0` block.
- For each complete `MPCC_OGAM1` through `MPCC_OGAM5` instance, the visible register families are:
  - `MPCC_OGAM_MODE`: 2-bit `MPCC_OGAM_MODE`.
  - `MPCC_OGAM_LUT_INDEX`: 9-bit LUT index.
  - `MPCC_OGAM_LUT_DATA`: 19-bit LUT data.
  - `MPCC_OGAM_LUT_RAM_CONTROL`: write-enable color mask, RAM select, and configuration/status fields.
  - RAM A and RAM B PWL setup registers for RGB start, start segment, linear slope, end, end slope/base, and paired region descriptors from regions `0_1` through `32_33`.
- The `MPCC_OGAM6` block is complete through RAM A and partially complete through RAM B region `20_21`; later RAM B region pairs are outside this chunk.
- Common region-pair layout is repeated throughout: lower region LUT offset at bits `0..8`, lower region segment count at bits `12..14`, upper region LUT offset at bits `16..24`, and upper region segment count at bits `28..30`.

## Control Flow

There is no executable control flow in this range. Runtime flow appears only in consumers that include this header and feed these constants into AMD display register helper macros.

The relevant consumer path is the DCN20 MPC output gamma programming code:

- Resource files instantiate per-MPCC register arrays with `MPC_REG_LIST_DCN2_0(inst)` and populate shared `mpc_shift`/`mpc_mask` tables via `MPC_MASK_SH_LIST_DCN2_0`.
- `dcn20_mpc.c` reads these mask/shift fields into gamma programming helpers, selects RAM A or RAM B through `MPCC_OGAM_LUT_RAM_CONTROL`, writes LUT index/data values, and programs the region start/end/slope registers for the selected MPCC instance.
- Higher-level DC color state enables or bypasses MPCC output gamma through `mpcc_ogam_mode`, `mpcc_ogam_select`, and PWL-disable state, but the mode decisions are outside this header chunk.

## State And Data Effects

- These macros have no storage and mutate no state by themselves.
- At compile time, they become constants used to initialize `struct dcn20_mpc_shift` and `struct dcn20_mpc_mask` fields and to generate register-field update operations.
- At runtime, incorrect values here would affect MMIO writes to MPC output gamma hardware: LUT RAM selection, LUT data indexing, channel write masks, configuration status polling, and PWL region packing for RGB RAM A/B.
- The repeated instance suffixes encode hardware instance identity. `MPCC_OGAM1` through `MPCC_OGAM6` are separate register namespaces even though most field layouts are identical.

## Dependencies

- This file is paired with `dcn_2_0_0_offset.h`, which supplies the register addresses; this chunk supplies only bit shifts and masks.
- Display code includes this header through DCN resource and DMUB paths, notably DCN20/201/21 resource setup and DMUB DCN20 code.
- The main software consumers are `sources/linux/drivers/gpu/drm/amd/display/dc/mpc/dcn20/dcn20_mpc.h` and `dcn20_mpc.c`, where `SF(...)`, `SRII(...)`, `REG_SET`, `REG_UPDATE_2`, and `REG_GET` depend on matching mask/shift names.
- Enum values for related MPCC OGAM concepts, such as RAM A/B selection and segment-count encodings, are outside this chunk in generated AMD enum headers such as `navi10_enum.h` and later SOC enum files.

## Risks And Invariants

- This is generated hardware interface data. Manual edits are high risk because a single wrong mask or shift silently redirects bitfield writes in display hardware registers.
- The chunk boundaries split generated register families. The first five lines finish a register begun before line 24920, and the final line omits the `MPCC_OGAM6_MPCC_OGAM_RAMB_REGION_20_21__MPCC_OGAM_RAMB_EXP_REGION21_NUM_SEGMENTS_MASK` definition at line 27396.
- Field-name spelling is part of the macro API. Consumers refer to suffixes such as `MPCC_OGAM_RAMA_EXP_REGION0_LUT_OFFSET` through generated `SF(...)` macros, so renaming or deduplicating definitions would break compilation.
- The RAM A and RAM B layouts must remain symmetric. The DCN20 MPC programming code switches between RAM A and RAM B while using the same abstract PWL field structure; layout divergence would corrupt bank-switched output gamma programming.
- Region-pair masks must remain positionally consistent across all MPCC instances. The region programming code treats `REGION_0_1` and `REGION_32_33` as endpoints for indexed region writes; instance-to-instance drift would affect only selected pipes and be hard to diagnose.
- The visible `MPCC_OGAM_LUT_RAM_CONTROL__MPCC_OGAM_LUT_WRITE_EN_MASK_MASK` name contains the repeated `MASK_MASK` pattern because the hardware field itself is named `LUT_WRITE_EN_MASK`; this should not be "cleaned up" by text normalization.

## Unresolved Cross-Chunk References

- The beginning of `MPCC_OGAM0` is before this range, including its mode, LUT, RAM A, and most RAM B definitions.
- The rest of `MPCC_OGAM6` RAM B region definitions continue after line 27395, starting with the missing region `21` segment-count mask and then regions `22_23` through `32_33`.
- Register address definitions for all referenced `MPCC_OGAM<n>` registers are in the paired offset header, not this chunk.
- The actual gamma LUT programming algorithms, color-transfer-function conversion, and register write helpers are outside this file in DC MPC and color-management code.
- Hardware reset values, legal enum meanings for `MPCC_OGAM_MODE`, and validation tests for output gamma behavior are not visible in this chunk.
