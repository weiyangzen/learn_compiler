# Chunk Research: chunk_f24d1a022bac_0027

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_12_0_sh_mask.h`  
Line range: 64637-64798

## Scope Notes

This chunk is the final section of the generated AMD DCE 12.0 shift/mask header. It starts in the middle of the `CRT17` register field list, completes the remaining VGA CRTC indexed-register field masks, defines the VGA graphics-controller indexed-register fields under `vgagrphind`, defines the VGA attribute-controller indexed-register fields under `vgaattrind`, and then closes the file's include guard.

The chunk contains no executable code, functions, types, or runtime initialization. Its API surface is a set of preprocessor constants used by register-access code to extract, compose, or update bitfields in legacy VGA-compatible display registers.

## APIs And Register Field Constants

The exported interface is the macro namespace for DCE 12.0 VGA indexed register fields:

- CRTC tail fields: `CRT17__WRAP_A15TOA0_MASK`, `CRT17__BYTE_MODE_MASK`, `CRT17__CRTC_SYNC_EN_MASK`, `CRT18__LINE_CMP_{__SHIFT,MASK}`, `CRT1E__GRPH_DEC_RD1_{__SHIFT,MASK}`, `CRT1F__GRPH_DEC_RD0_{__SHIFT,MASK}`, and `CRT22__GRPH_LATCH_DATA_{__SHIFT,MASK}`.
- VGA graphics-controller indexed registers in address block `vgagrphind`:
  - `GRA00` set/reset bits 0-3.
  - `GRA01` set/reset enable bits 0-3.
  - `GRA02` color compare nibble.
  - `GRA03` rotate count and function-select bits.
  - `GRA04` read-map select bits.
  - `GRA05` write mode, read mode, CGA odd/even, odd/even shift, and packed graphics controls.
  - `GRA06` graphics/text mode, odd/even mode, and address-select fields.
  - `GRA07` color-don't-care bits 0-3.
  - `GRA08` bit mask byte.
- VGA attribute-controller indexed registers in address block `vgaattrind`:
  - `ATTR00` through `ATTR0F` palette-entry fields, each exposing `ATTR_PAL` at shift 0 with mask `0x3F`.
  - `ATTR10` mode-control bits for graphics mode, monochrome emulation, line graphics, blink, pan-top-only, pixel-clock divide-by-two, and color-select enable.
  - `ATTR11` overscan color byte.
  - `ATTR12` color-plane enable and video-status mux fields.
  - `ATTR13` pixel panning nibble.
  - `ATTR14` color-select low/high fields.

All field macros follow the local generated convention `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. The corresponding indexed register numbers are not defined in this chunk; for example, `ixCRT17`, `ixGRA00`, and `ixATTR10` are in `dce_12_0_offset.h`.

## Control Flow

There is no runtime control flow. The only preprocessor control-flow action visible here is the closing `#endif` for `_dce_12_0_SH_MASK_HEADER`, whose opening guard is at the top of the file.

At compile time, users include this header and combine the constants with register read/modify/write helper macros or inline expressions. A typical dependency pattern is:

1. Select the indexed register address from the paired offset header, such as an `ixCRT*`, `ixGRA*`, or `ixATTR*` constant.
2. Read or prepare an 8-bit VGA indexed-register value through the relevant AMDGPU/DC register-access abstraction.
3. Use this chunk's mask and shift macros to isolate or encode a field.
4. Write the modified value back through the same indexed-register path.

## State And Data Model

The state represented by this chunk is hardware state, not C object state. Each macro describes the position and width of a field inside an indexed VGA register byte:

- Most masks are single-bit flags (`0x01L`, `0x02L`, `0x04L`, etc.).
- Some fields are packed nibbles or multi-bit controls, such as `GRA03__GRPH_ROTATE_MASK` (`0x07L`), `GRA03__GRPH_FN_SEL_MASK` (`0x18L`), `GRA06__GRPH_ADRSEL_MASK` (`0x0CL`), `ATTR12__ATTR_VSMUX_MASK` (`0x30L`), and `ATTR14__ATTR_CSEL2_MASK` (`0x0CL`).
- Several full-byte fields use `0xFFL`, including `CRT18__LINE_CMP_MASK`, `CRT1F__GRPH_DEC_RD0_MASK`, `CRT22__GRPH_LATCH_DATA_MASK`, `GRA08__GRPH_BMSK_MASK`, and `ATTR11__ATTR_OVSC_MASK`.
- The palette entries `ATTR00` through `ATTR0F` expose only six low bits via `0x3FL`.

Because these are macros, no memory is allocated and no state is mutated by the header itself. State changes occur only in external code that consumes these constants during hardware register accesses.

## Dependencies

This chunk depends structurally on the rest of `dce_12_0_sh_mask.h` for the header guard and for preceding DCE 12.0 register field definitions. It also depends on the paired DCE 12.0 register offset definitions in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_12_0_offset.h`, where the indexed register selector values such as `ixCRT17`, `ixGRA00`, and `ixATTR10` are defined.

Searches in `sources/linux/drivers/gpu/drm/amd` show direct includes of `dce/dce_12_0_sh_mask.h` from DCE 12.0 AMDGPU/DC implementation files, including `amdgpu/gmc_v9_0.c`, DCE 12.0 timing-generator code, GPIO factory/translation code, IRQ service code, HW sequencer code, and resource code. A targeted search outside generated `*_sh_mask.h` headers did not find direct references to the exact `CRT17__`, `GRAxx__`, or `ATTRxx__` macro names from this chunk, so any use may be indirect, conditional, absent in this source snapshot, or limited to generated/register-table contexts not matched by the exact-name search.

The field values are duplicated across related AMD display-generation headers, including DCE and DCN shift/mask files. That duplication suggests these are legacy VGA-compatible bit definitions carried across display ASIC generations.

## Risks And Edge Cases

- The requested range begins after the `CRT17` shift definitions and several `CRT17` masks. A reader of only this chunk sees the final three `CRT17` masks but not the full `CRT17` field group; the immediately preceding lines are needed for the complete register definition.
- The macros encode 8-bit indexed VGA registers, but the constants are written as C long literals with an `L` suffix. Callers must still preserve register-access width and avoid treating the field mask as implying a 32-bit hardware register.
- `ATTR00` through `ATTR0F` intentionally expose only six palette bits. Code that assumes full-byte palette fields would incorrectly preserve or modify reserved/high attribute bits.
- Multi-bit masks require correct shift/mask pairing. For example, `GRA03__GRPH_FN_SEL_MASK` is `0x18L` with shift 3, while `ATTR12__ATTR_VSMUX_MASK` is `0x30L` with shift 4; using a mask without shifting normalized values would produce wrong field encodings.
- The chunk ends the entire header. Any generated update that appends definitions after this point would have to move the final `#endif`; otherwise new definitions would fall outside the include guard or be omitted.
- Since these are generated hardware constants, hand edits carry a high regression risk. Changing any value can silently corrupt low-level display/VGA state programming.

## Unresolved Cross-Chunk References

- The start of the `CRT17` field group is before line 64637, including shifts for `WRAP_A15TOA0`, `BYTE_MODE`, and `CRTC_SYNC_EN`, plus masks for earlier `CRT17` fields.
- The definitions for earlier CRTC indexed registers (`CRT00` through `CRT16`) are before this chunk and are needed to understand the full `vgacrtcind` address block.
- The include guard opening, copyright/license block, and the large set of DCE display-controller register masks are before this chunk.
- Paired register offset constants such as `ixCRT18`, `ixGRA05`, and `ixATTR14` are outside this file in `dce_12_0_offset.h`.
- Actual register access helpers, locking rules, indexed-port sequencing, and read/modify/write behavior are defined in AMDGPU/DC source outside this generated shift/mask header.
