# Chunk Research: chunk_1b693a191392_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_sh_mask.h`
Line range: 2380-4737

## Scope

This chunk covers generated shift and mask macros for the AMD DPCS 4.2.2 register header. It contains 2,177 `#define` entries: 1,083 `__SHIFT` macros and 1,094 `_MASK` macros. There is no executable C control flow in this range; the exported surface is the set of preprocessor constants used by AMD display/DC register access code to encode and decode hardware register fields.

The chunk starts in the middle of the `RDPCSTX3_RDPCSTX_CLOCK_CNTL` register field list and ends in the middle of the `DCIO_UNIPHY1_UNIPHY_MACRO_CNTL_RESERVED*` reserved-register sequence. It also contains complete address-block sections for `dpcssys_dpcs0_rdpcstx4_dispdec`, `dpcssys_dcio_dcio_dispdec`, and `dpcssys_dcio_dcio_chip_dispdec`, plus the beginning of `dpcssys_dcio_dcio_uniphy1_dispdec`.

## APIs and Exported Constants

- Register-field APIs are generated as paired constants named `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`. Consumers can compute a field value with `(reg & MASK) >> SHIFT` or prepare a write value with `(value << SHIFT) & MASK`.
- `RDPCSTX3_*` macros continue the third RDPCS TX block. Visible registers include clock control, interrupt control, TX PLL update data/address/data, SRAM control, scratch/spare, `CNTL2`, DMCU DPALT block control, debug config, PHY control registers `PHY_CNTL0` through `PHY_CNTL17`, PHY fuse registers, PHY RX load value, DPALT PHY control, DPALT control, `DEBUG_CONFIG2`, `RDPCS_CNTL3`, and TX PLL update override registers.
- `RDPCSTX4_*` macros provide the equivalent register-field namespace for the fourth RDPCS TX block. Unlike `RDPCSTX3`, this chunk includes the full `RDPCSTX4_RDPCSTX_CNTL` register from its first shift field through the later PHY, DPALT, debug, and PLL override blocks.
- `DC_GENERICA`, `DC_GENERICB`, `DCIO_CLOCK_CNTL`, `DC_REF_CLK_CNTL`, `UNIPHY[A-E]_*`, `DCIO_WRCMD_DELAY`, `DC_PINSTRAPS`, `INTERCEPT_STATE`, `DCIO_BL_PWM_FRAME_START_DISP_SEL`, GSL/genlock pad controls, and `DCIO_SOFT_RESET` define general DCIO/display decode field masks.
- `DC_GPIO_*` macros define GPIO, DDC, HPD, GENLK, power-sequence, pad-strength, AUX, RX enable, pull-up, and related field masks for the DCIO chip block. These include register families such as `DC_GPIO_GENERIC_*`, `DC_GPIO_DDC[1-5]_*`, `DC_GPIO_DDCVGA_*`, `DC_GPIO_GENLK_*`, `DC_GPIO_HPD_*`, `DC_GPIO_PWRSEQ[0-1]_EN`, `DC_GPIO_TX12_EN`, `DC_GPIO_AUX_CTRL_[0-5]`, `DC_GPIO_RXEN`, and `DC_GPIO_PULLUPEN`.
- `PHY_AUX_CNTL` and `DC_GPIO_AUX_CTRL_5` fields are directly shaped for the AMD DC DDC/AUX register tables. For example, `ddc_regs.h` composes `DC_GPIO_AUX_CTRL_5__DDC_PAD##cd##_I2CMODE##mask_sh` through DDC mask/shift list macros.
- `AUXI2C_PAD_ALL_PWR_OK` exports per-AUX/I2C PHY power-good status bits for PHY 1 through PHY 6.
- `DCIO_UNIPHY1_UNIPHY_MACRO_CNTL_RESERVED0` through `RESERVED14` expose full-register reserved fields with shift `0x0` and mask `0xFFFFFFFFL`; the sequence continues beyond this chunk.

## Control Flow

There is no runtime control flow, function call, branching, or data-structure mutation in this chunk. The effective control-flow contract is compile-time macro expansion:

1. ASIC-specific register list headers include this file through the AMD display register stack.
2. Higher-level macros such as `REG(...)`, `SF_DDC(...)`, `REG_FIELD(...)`, and register-list initializers paste register and field names.
3. The pasted names resolve to the `__SHIFT` and `_MASK` constants from this header.
4. Runtime register helpers use those constants to build masks, shifts, and typed register tables for MMIO read/write paths.

The ordering in the file is still meaningful for maintainability and generation validation: comments introduce address blocks and registers, followed by all shift definitions and mask definitions for that register. Repeated RDPCS TX blocks are structurally parallel, so consumers can select a transmitter instance by using the matching register namespace.

## State and Data Model

- This chunk does not allocate or mutate state. It defines preprocessor symbols in the global include namespace guarded by the file-level include guard declared earlier in the file.
- The represented state is hardware register layout: bit positions, bit widths, lane numbering, status bits, control bits, reset/power-gate controls, FIFO controls, DPALT controls, AUX/DDC pad controls, HPD GPIO state, and reserved register words.
- Single-bit fields have masks with one set bit at the corresponding shift. Multi-bit fields use contiguous masks, for example lane control bundles, voltage/pre-emphasis tuning fields, TX width fields, AUX hysteresis/VOD tuning fields, and GPIO mux/strength controls.
- `RDPCSTX3` and `RDPCSTX4` state is lane-oriented. Many fields repeat for TX lanes 0-3 with regular spacing, especially reset/disable/clock-ready/data-enable/request/acknowledge fields and per-lane training/tuning controls.
- DCIO GPIO state is connector-oriented. DDC, HPD, AUX, and pull-up fields repeat across logical connectors or PHY pads, with masks for enable, input/output value, mask, pull-down/pull-up, receive enable, and I2C/AUX pad mode.

## Dependencies

- This header depends only on the C preprocessor and the outer include guard in `dpcs_4_2_2_sh_mask.h`; this chunk itself has no includes.
- It is paired with address/register offset headers for the same ASIC family, typically `dpcs_4_2_2_offset.h`, because shift/mask constants are useful only with the matching MMIO register addresses.
- AMD display/DC register table code depends on the exact generated names. Token-pasting helpers in headers such as `sources/linux/drivers/gpu/drm/amd/display/dc/gpio/ddc_regs.h` derive symbol names like `DC_GPIO_DDC1_MASK__DC_GPIO_DDC1DATA_PD_EN_MASK` and `DC_GPIO_AUX_CTRL_5__DDC_PAD1_I2CMODE__SHIFT`.
- Register access helpers elsewhere in the AMDGPU driver assume Linux fixed-width integer types and 32-bit register values; masks in this chunk are written with an `L` suffix and are intended to fit in 32-bit register fields.
- Hardware semantics for each bit are external to this generated header. The comments and names identify registers/fields, but valid sequencing, reset timing, read-only versus write-one-to-clear behavior, and side effects are determined by DCN/DPCS hardware documentation and driver code outside this chunk.

## Risks and Invariants

- Name stability is a hard ABI between generated headers and driver token-pasting macros. Renaming a register or field macro without updating all generated register-list users will fail compilation or, worse, select an unintended field if a similarly named macro exists.
- Shift/mask pairing must remain exact. A bad mask, stale shift, or off-by-one lane field can corrupt unrelated register bits in MMIO writes.
- This chunk starts after the first several `RDPCSTX3_RDPCSTX_CLOCK_CNTL` shift fields. Any validator or merge step must combine this chunk with the previous chunk before judging the completeness of that register.
- `RDPCSTX3` and `RDPCSTX4` are near-duplicate namespaces. Copy-generation mistakes are easy to miss because the field shapes are intentionally similar but refer to different hardware transmitter instances.
- Multi-bit fields require callers to mask shifted values before writes. The header only defines the valid bit window; it does not constrain values.
- Several registers include status or clear fields, such as interrupt FIFO errors, update-pending bits, power-stable bits, clock-ready bits, and error-clear fields. Treating all fields as ordinary read/write controls would be unsafe; the correct access behavior is external.
- Reserved full-register masks for `DCIO_UNIPHY1_UNIPHY_MACRO_CNTL_RESERVED*` expose `0xFFFFFFFFL` fields. Driver code should not infer that writing arbitrary values is safe merely because the mask covers all bits.
- Generated headers are usually not hand-edited. Manual edits risk desynchronizing this file from AMD's register database and sibling ASIC versions.

## Unresolved Cross-Chunk References

- Lines before 2380 contain the beginning of `RDPCSTX3_RDPCSTX_CLOCK_CNTL` and all of `RDPCSTX3_RDPCSTX_CNTL`; this chunk only has the tail of the clock-control shifts plus all clock-control masks.
- Lines after 4737 continue `DCIO_UNIPHY1_UNIPHY_MACRO_CNTL_RESERVED15` and later reserved entries. The complete size and end of the `dpcssys_dcio_dcio_uniphy1_dispdec` address block are outside this chunk.
- The file-level include guard, SPDX/license block, and early address-block context are outside this chunk but apply to it.
- The matching register offset definitions and the higher-level AMD display register initialization tables are outside this chunk. They are needed to map these masks and shifts to actual MMIO addresses and runtime structs.
- Semantic sequencing for PHY power, DPALT mode, PLL updates, FIFO control, AUX/DDC pad selection, GPIO enables, and interrupt clearing is not encoded here and must be researched in the driver code that consumes these constants.
