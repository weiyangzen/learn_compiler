# Chunk Research: chunk_162272c1a478_0006

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_12_0_offset.h`
Line range: 12717-15221

## Scope

This chunk is a generated register-offset section for AMD DCE 12.0 display PHY register blocks. It contains only C preprocessor `#define` constants and address-block comments; there are no functions, types, runtime branches, or executable statements. The exported surface is a set of `mm...` register offset macros plus paired `..._BASE_IDX` macros used by downstream register-access code.

The range starts inside the `DCIO_UNIPHY1` reserved macro-control run and ends inside the `DCIO_UNIPHY6` reserved macro-control run. Complete repeated blocks for UNIPHY/COMBOPHY instances 2 through 5 are visible, plus complete COMBOPHY common/TX/PLL blocks for instance 1 and a partial UNIPHY6 block.

## APIs and Exported Macros

The chunk contributes 2,425 `#define` lines:

- 1,212 register offset macros, usually named `mm<block>_<register>`, such as `mmDC_COMBOPHYTXREGS3_CMD_BUS_TX_CONTROL_LANE0`.
- 1,213 base-index metadata macros named `<offset_macro>_BASE_IDX`, all with value `2`.
- The extra base-index count is caused by line 12717, which is `mmDCIO_UNIPHY1_UNIPHY_MACRO_CNTL_RESERVED90_BASE_IDX`; its paired offset macro is just before the chunk.

Visible address blocks:

- `dce_dc_dc_combophycmregs1_dispdec`, base `0x320`, lines 12858-12893: `COMMON_FUSE1..3`, common TX/control/reset/calibration registers, and `COMMON_DISP_RFU1..7`.
- `dce_dc_dc_combophytxregs1_dispdec`, base `0x320`, lines 12894-13025: per-lane TX controls for lanes 0-3.
- `dce_dc_dc_combophypllregs1_dispdec`, base `0x320`, lines 13026-13053: PLL frequency, bandwidth, calibration, loop, regulator, observe, and DFT output registers.
- `dce_dc_dcio_uniphy2_dispdec`, base `0x640`, lines 13054-13377: `UNIPHY_MACRO_CNTL_RESERVED0..159`.
- `dce_dc_dc_combophycmregs2_dispdec`, `dce_dc_dc_combophytxregs2_dispdec`, and `dce_dc_dc_combophypllregs2_dispdec`, base `0x640`, lines 13378-13573.
- `dce_dc_dcio_uniphy3_dispdec`, base `0x960`, lines 13574-13897: `RESERVED0..159`.
- `dce_dc_dc_combophycmregs3_dispdec`, `dce_dc_dc_combophytxregs3_dispdec`, and `dce_dc_dc_combophypllregs3_dispdec`, base `0x960`, lines 13898-14093.
- `dce_dc_dcio_uniphy4_dispdec`, base `0xc80`, lines 14094-14417: `RESERVED0..159`.
- `dce_dc_dc_combophycmregs4_dispdec`, `dce_dc_dc_combophytxregs4_dispdec`, and `dce_dc_dc_combophypllregs4_dispdec`, base `0xc80`, lines 14418-14613.
- `dce_dc_dcio_uniphy5_dispdec`, base `0xfa0`, lines 14614-14937: `RESERVED0..159`.
- `dce_dc_dc_combophycmregs5_dispdec`, `dce_dc_dc_combophytxregs5_dispdec`, and `dce_dc_dc_combophypllregs5_dispdec`, base `0xfa0`, lines 14938-15133.
- `dce_dc_dcio_uniphy6_dispdec`, base `0x12c0`, lines 15134-15221: partial `RESERVED0..42`.

The COMBOPHY TX blocks have a stable per-instance shape: each instance exports lane 0 through lane 3, and each lane exports `CMD_BUS_TX_CONTROL`, `MARGIN_DEEMPH`, `CMD_BUS_GLOBAL_FOR_TX`, and `TX_DISP_RFU0..12`. The COMBOPHY PLL blocks have a stable 12-register shape: `FREQ_CTRL0..3`, `BW_CTRL_COARSE`, `BW_CTRL_FINE`, `CAL_CTRL`, `LOOP_CTRL`, `VREG_CFG`, `OBSERVE0`, `OBSERVE1`, and `DFT_OUT`.

## Control Flow

There is no executable control flow. The only ordering is declarative:

1. Continuation of UNIPHY1 reserved register aliases.
2. COMBOPHY common, TX, and PLL aliases for instance 1.
3. Full repeated groups for instances 2, 3, 4, and 5: UNIPHY reserved aliases followed by COMBOPHY common/TX/PLL aliases at the same base address.
4. Start of UNIPHY6 reserved aliases.

Downstream code controls behavior by selecting these constants in register read/write macros. This chunk itself does not decide which display PHY, lane, PLL, or reserved register is accessed.

## State and Data Model

The state represented here is static hardware address metadata:

- Offset values progress in contiguous hexadecimal ranges. For example, `UNIPHY2_RESERVED0..159` spans `0x22ce..0x236d`, and `COMBOPHYTXREGS5` spans `0x2546..0x2585`.
- Every visible complete register macro has an associated `_BASE_IDX` value of `2`, indicating the register base aperture/index expected by the AMD register-access layer.
- Several named COMBOPHY aliases share offset values with UNIPHY reserved aliases at the same instance base. For example, `mmDCIO_UNIPHY2_UNIPHY_MACRO_CNTL_RESERVED0` and `mmDC_COMBOPHYCMREGS2_COMMON_FUSE1` both resolve to `0x22ce`. This appears intentional: reserved UNIPHY macro-control slots are also exposed through more semantic COMBOPHY common/TX/PLL names.

## Dependencies

Visible dependencies are convention-based rather than include-based:

- Consumers must use the generated `mm...` macro names exactly; there is no type safety or namespace isolation beyond macro naming.
- Consumers must pair register offsets with the corresponding `_BASE_IDX` value where the AMDGPU/DC register access macros require a base index.
- Bit masks, shifts, and field meanings are not present in this offset header slice. They are expected to come from sibling generated register headers or from display driver code that knows these register layouts.
- The address-block comments and base-address comments are metadata for readers/generation provenance; the C preprocessor does not use them.

## Risks

- Because this is macro-only generated hardware metadata, a wrong numeric offset or missing `_BASE_IDX` silently redirects MMIO access at compile time. There is no local runtime guard.
- The repeated structure is easy to edit incorrectly by hand. Instance numbers, lane numbers, and offset progressions must remain synchronized.
- The aliasing between `DCIO_UNIPHYn_UNIPHY_MACRO_CNTL_RESERVED*` and `DC_COMBOPHY*REGSn_*` can confuse audits: the same numeric offset may have both a reserved-style name and a semantic COMBOPHY name.
- The chunk boundary creates an orphan `_BASE_IDX` at the start. Any chunk-local validator that expects strict offset/base-index pairs would report a false mismatch unless it accounts for the previous chunk.
- The chunk ends before the full UNIPHY6 reserved range is visible, so this chunk alone cannot verify whether `UNIPHY6_RESERVED43..159` and later COMBOPHY6 aliases remain consistent.

## Unresolved Cross-Chunk References

- The offset macro for `mmDCIO_UNIPHY1_UNIPHY_MACRO_CNTL_RESERVED90_BASE_IDX` is immediately before line 12717. The visible continuation then covers `UNIPHY1_RESERVED91..159`.
- The address-block header and earlier `UNIPHY1_RESERVED0..90` definitions are in a previous chunk, so this report cannot fully validate the UNIPHY1 block shape.
- `DCIO_UNIPHY6` continues after line 15221 with `UNIPHY_MACRO_CNTL_RESERVED43` and later entries. The rest of UNIPHY6, plus any COMBOPHY6 common/TX/PLL blocks, belong to a later chunk.
- Field-level definitions for these offsets are outside this chunk; any final merged report should correlate these offset names with the corresponding mask/shift headers if those files are part of the larger research scope.
