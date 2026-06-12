# Chunk Research: chunk_c4ec6413b274_0017

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_12_0_sh_mask.h`
Line range: 39671-42138

## Scope

This chunk is a generated AMD DCE 12.0 register field header slice. It contains C preprocessor constants only: `__SHIFT` values and `_MASK` values for fields in display encoder register blocks. There are no functions, structs, variables, inline helpers, or executable statements in this range.

The visible range starts inside the DIG2 audio/infoframe/TMDS field block, covers all visible DP2, DIG3, and DP3 field blocks, and ends at the first comment for `DIG4_HDMI_ACR_48_0` after defining `DIG4_HDMI_ACR_44_1`. The actual register addresses live in the companion `dce_12_0_offset.h`; this file supplies bit layout metadata for those addresses.

## APIs And Data Defined

- The public API surface is macro definitions of the form `<register>__<field>__SHIFT` and `<register>__<field>_MASK`.
- DIG2 coverage in this chunk includes the tail of the DIG2 stream encoder fields: ISRC2 bytes, AVI and MPEG infoframe payload fields, generic packet payload fields, HDMI generic packet control, HDMI ACR values/status, AFMT audio metadata, IEC 60958 channel-status fields, AFMT CRC/ramp/status/audio packet controls, VBI/infoframe/audio source controls, DIG back-end controls, TMDS controls, DIG version/lane enable, and AFMT control.
- DP2 coverage includes DisplayPort link, pixel format, MSA colorimetry/misc/timing, stream enable/status, steer FIFO, video M/N, framing, HBR2 eye pattern, VBID, interrupts, DPHY controls/training symbols/8b10b/PRBS/scrambler/CRC/fast training, MSA timing overrides, secondary-data controls/framing/audio timestamp/packet control, MST MSE rate and slot-allocation controls/status, and DPHY byte/symbol swap and HBR2 pattern control fields.
- DIG3 coverage mirrors a full stream encoder instance: front-end control, output CRC, clock/test/random patterns, FIFO status, HDMI control/status/packet controls, AFMT interrupt status marker, GC/audio packet/ISRC/infoframe/generic packet/audio controls, TMDS controls, DIG version/lane enable, and AFMT control.
- DP3 coverage mirrors the DP2 block with equivalent `DP3_` register names and fields.
- DIG4 coverage starts another stream encoder instance and includes front-end/output CRC/clock/test/FIFO/HDMI/AFMT/ISRC/infoframe/generic packet fields through `DIG4_HDMI_ACR_44_1`; `DIG4_HDMI_ACR_48_0` is only introduced by the final comment in this chunk.
- By prefix count, this range defines 436 DIG2 macros, 342 DP2 macros, 648 DIG3 macros, 342 DP3 macros, and 388 DIG4 macros.

## Control Flow

There is no runtime control flow in this header chunk. The macros are consumed at compile time by register access tables and helpers in the AMD display driver.

The typical control path is indirect:

- DCE120 resource setup includes `dce_12_0_offset.h` and this `dce_12_0_sh_mask.h`.
- Register-list macros such as `SRI(reg_name, block, id)` build per-instance register addresses from `mmDIG{id}_...` or `mmDP{id}_...` offset macros.
- Field-list macros such as `SE_SF(reg_name, field_name, post_fix)` expand to the shift/mask constants from this file and populate shift/mask structs, for example `se_shift` and `se_mask` in `dce120_resource.c`.
- Runtime code then uses `REG_UPDATE`, `REG_GET`, `REG_SET`, and related helpers. Those helpers combine a register address with the field shift and mask to read, modify, or write the relevant MMIO register bits.

Visible fields are used by HDMI/DP stream setup, audio packet programming, infoframe transmission, link training status, MST secondary-data scheduling, CRC/debug paths, and stream encoder source/lane control, but the policy decisions and MMIO operations are outside this chunk.

## State And Data Effects

- This chunk itself has no storage and mutates no state.
- The constants define how later code interprets and writes hardware register state. A wrong mask or shift can redirect writes to the wrong bit positions or misread hardware status.
- State affected by consumers includes HDMI deep color and packet generation, ACR audio clock recovery parameters, AFMT audio/infoframe packet contents, DisplayPort video stream enable/status, DP link-training completion/status, DPHY training/CRC/scrambling controls, MST MSE rate/slot allocation, DIG source selection/start/lane enable, and TMDS encoding/control bits.
- The macros assume 32-bit register-field packing. Most masks use `L`-suffixed hexadecimal constants such as `0xFFFFF000L`, `0xC0000000L`, or byte lane masks.

## Dependencies

- The file is guarded by `_dce_12_0_SH_MASK_HEADER` and is intended to be included alongside DCE 12.0 offset definitions.
- Consumers depend on matching register-address macros in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_12_0_offset.h`, such as `mmDIG2_AFMT_AVI_INFO0`, `mmDP2_DP_LINK_CNTL`, `mmDIG3_HDMI_CONTROL`, and `mmDIG4_DIG_FE_CNTL`.
- DCE120 display code includes this header from modules such as `dce120_resource.c`, `dce120_timing_generator.c`, `dce120_hwseq.c`, GPIO translation/factory code, IRQ service code, and some amdgpu initialization paths.
- Register helper dependencies are outside the chunk: `reg_helper.h` defines `FN(reg_name, field)` and the `REG_*` helper family, while DCE stream/link encoder headers define field-list macros such as `SE_COMMON_MASK_SH_LIST_DCE120` and link register lists.
- Hardware semantic dependencies come from the DCE 12.0 display register specification. The header does not document valid enumerated values for fields such as pixel encoding, color depth, lane enable, or packet control modes.

## Risks And Invariants

- The chunk boundaries are not semantic module boundaries. The first line continues the existing `DIG2_AFMT_ISRC2_0` block from the previous chunk, and the final line is only the comment starting the next `DIG4_HDMI_ACR_48_0` block.
- Register prefix consistency is critical. `DIG2_`, `DIG3_`, `DIG4_`, `DP2_`, and `DP3_` macros must match the companion `mmDIG2_`, `mmDIG3_`, `mmDIG4_`, `mmDP2_`, and `mmDP3_` address macros and the resource table instance IDs.
- Shift/mask pairs must agree. For each field, the mask should occupy exactly the field width at the advertised shift; editing only one side silently corrupts `REG_UPDATE` and `REG_GET` behavior.
- Many blocks are instance copies. Copy/paste or generator errors that make one instance differ from its siblings can cause only one connector/link instance to fail, which is harder to detect than a global compile failure.
- Fields that expose status or clear-on-write behavior, such as interrupt/status, CRC, FIFO status, or link status fields, are especially sensitive because a wrong mask may clear or sample unrelated hardware state.
- Literal width and suffixes should be preserved. Several high-bit masks rely on the existing hexadecimal values and `L` suffixes; mechanical formatting should not reinterpret them as signed narrow constants.
- This generated header has no local tests or assertions. Correctness is mainly validated by compile-time expansion and hardware/display behavior.

## Unresolved Cross-Chunk References

- The beginning of `DIG2_AFMT_ISRC2_0` and earlier DIG2 HDMI/control fields are before this chunk.
- The rest of the DIG4 ACR, audio, TMDS, AFMT, DP4, and later display encoder/register blocks continue after this chunk.
- The matching address definitions for all registers are in `dce_12_0_offset.h`, outside the requested range.
- The stream/link/audio encoder structs and DCE120 resource initialization that consume these masks are outside this header chunk.
- Runtime behavior for HDMI/DP programming, link training, MST scheduling, audio packet setup, infoframe checksum generation, and CRC/status handling is implemented in display driver source files outside this range.
