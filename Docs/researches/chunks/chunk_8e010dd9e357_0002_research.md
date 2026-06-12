# Chunk Research: chunk_8e010dd9e357_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_12_0_offset.h`  
Line range: 2499-5109

## Scope

This chunk is a generated-style AMD DCE 12.0 register-offset header slice. It contains only preprocessor register offset macros and matching `*_BASE_IDX` macros; there are no functions, structs, enums, includes, or executable statements in this range.

The range begins in the middle of the `dce_dc_dispdec` address block and then covers these visible block families:

- Tail of the global display decoder block: `mmDCRX_PHY_MACRO_CNTL_RESERVED17` through `RESERVED379`, audio CRC/test controls for I2S/SPDIF, and `ZCAL_MACRO_CNTL_RESERVED0` through `RESERVED4`.
- Azalia function-0 stream, codec endpoint, and input endpoint windows: streams 0-15, endpoints 0-7, and input endpoints 0-7.
- Display pipe 0 blocks: `DCP0`, `LB0`, `DCFE0`, `DC_PERFMON3`, `DMIF_PG0`, `SCL0`, `BLND0`, `CRTC0`, and `FMT0`.
- Display pipe 1 blocks: `DCP1`, `LB1`, `DCFE1`, `DC_PERFMON4`, `DMIF_PG1`, `SCL1`, `BLND1`, `CRTC1`, and `FMT1`.
- Start of display pipe 2: `DCP2_GRPH_ENABLE` through `DCP2_GRPH_X_START`.

Within the requested range there are 2407 `#define` lines: 1203 register offset macros and 1204 `*_BASE_IDX` companion macros. The count is intentionally unbalanced because line 2499 is only the `mmDCRX_PHY_MACRO_CNTL_RESERVED16_BASE_IDX` companion for a register offset defined in the previous chunk.

## APIs And Data Surface

The exposed API is entirely macro-based. Each hardware register is represented by:

- `mm<name>`: a register offset value, for example `mmDCP0_GRPH_CONTROL 0x055b`, `mmCRTC0_CRTC_CONTROL 0x06ef`, or `mmFMT1_FMT_CONTROL 0x0946`.
- `mm<name>_BASE_IDX`: a base-index selector, usually `2` in this chunk. The VGA page macros before this range use base index `0`, but all visible DCRX/Azalia/display-pipe macros in this slice use `2`.

The chunk's display pipe data surface is highly regular:

- `DCP0` and `DCP1` each expose 153 register offsets for graphics enable/control, surface address high/low pairs, pitch, viewport start/end, gamma/LUT, prescale, input/output CSC, regamma, alpha, stereo, cursor, viewport split, DVMM/PTE, hub request, and surface counter controls. `DCP2` starts the same template but this chunk ends after its early graphics viewport macros.
- `LB0` and `LB1` each expose 32 line-buffer and blanking registers, including data format, keyer color, memory size/status, VLINE status, sync reset selection, buffer-level status/control, and MVP line-buffer controls.
- `DCFE0` and `DCFE1` each expose 7 front-end clock, VLINE control/status, SOFT_RESET, and FLUSH registers.
- `DMIF_PG0` and `DMIF_PG1` each expose 11 pipe arbitration, chunk ID, priority, URGENCY, STUTTER, VM, DVMM, and status registers.
- `SCL0` and `SCL1` each expose 29 scaler coefficient RAM, tap, mode, viewport, H/V ratio/init, recout, update, autocal, manual scaler, round offset, and mode-change-mask registers.
- `BLND0` and `BLND1` each expose 7 blender control, VGA control, underflow, viewport, SM control, and update-status registers.
- `CRTC0` and `CRTC1` each expose 106 timing-generator registers for horizontal/vertical timing, sync, vtotal min/max/control, test/debug/status, stereo, snapshot, interrupts, update locks, colors, CRC windows/data, external timing sync, static screen, 3D, GSL, range timing, and DRR.
- `FMT0` and `FMT1` each expose 17 formatter registers for component clamp, dynamic expansion, bit depth, dither seeds, clamp control, CRC masks/signatures, side-by-side stereo, and 4:2:0 hblank timing.

Azalia macros expose index/data pairs only:

- `AZF0STREAM0`-`AZF0STREAM15` each provide `AZALIA_STREAM_INDEX` and `AZALIA_STREAM_DATA`.
- `AZF0ENDPOINT0`-`AZF0ENDPOINT7` each provide codec endpoint index/data.
- `AZF0INPUTENDPOINT0`-`AZF0INPUTENDPOINT7` each provide codec input endpoint index/data.

## Control Flow

There is no direct control flow in this chunk. Runtime behavior is created by consumers that include this header and use the macros in register access helpers, register tables, or offset calculations.

The visible control-flow pattern in consumers is table-driven:

- DCE 12.0 display code includes this offset header together with `dce_12_0_sh_mask.h`, then uses the offsets with register read/write helper macros.
- Timing-generator code reads and writes `CRTC0_*` register names plus per-instance offsets derived from `CRTC1_* - CRTC0_*`, so the repeated CRTC0/CRTC1 layout here supports generic controller selection.
- Hardware sequencer and resource code similarly derive per-instance offsets from DCP/CRTC/FMT base register differences instead of hard-coding every pipe instance separately.
- IRQ service and GPIO/factory/translation code include this same header to bind DCE 12.0 interrupt and GPIO metadata to the correct register offsets.

Any ordering requirements, polling loops, locking, or error handling are outside this header. This chunk only supplies numeric constants used by those flows.

## State And Invariants

The represented state is immutable hardware address-map data encoded as C preprocessor constants.

Important invariants visible in this range:

- Register definitions are intended to appear as pairs: one offset macro followed by one `_BASE_IDX` macro. The only pair break inside the requested range is at the line-range start, where `mmDCRX_PHY_MACRO_CNTL_RESERVED16` is just before the chunk.
- `DCRX_PHY_MACRO_CNTL_RESERVED17` through `RESERVED379` are a contiguous reserved-register run from `0x2c17` through `0x2d81`, followed by audio CRC/test controls at `0x2d82`-`0x2d94` and ZCAL reserved registers at `0x2d96`-`0x2d9a`.
- Azalia stream offsets 0-7 occupy `0x0458`-`0x0467`, endpoint offsets occupy `0x0480`-`0x04ab`, stream offsets 8-15 occupy `0x0520`-`0x052f`, and input endpoint offsets occupy `0x0534`-`0x0551`.
- Pipe 0 and pipe 1 display blocks follow the same register templates with a consistent `0x200` offset delta for matching DCP/LB/DCFE/perfmon/DMIF/SCL/BLND/CRTC/FMT registers.
- The next pipe template starts at `DCP2` with a further `0x200` delta from `DCP1`; this chunk ends before the full `DCP2` block is visible.
- Address-block comments give local base addresses for the generated map, but the `mm*` values are already the offsets consumed by driver code.

## Dependencies

Direct dependencies are minimal: this file depends only on the C preprocessor and on the header guard that was opened before this chunk.

Semantic dependencies are stronger:

- The constants must match the DCE 12.0 hardware register map and the matching bitfield definitions in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_12_0_sh_mask.h`.
- Consumers rely on exact macro names. Examples from the driver tree include DCE 12.0 timing generator, hardware sequencer, resource, IRQ service, GPIO translate/factory, and `amdgpu/gmc_v9_0.c` include paths.
- Repeated pipe layout is used by generic display code that computes instance offsets from macro differences such as `mmCRTC1_CRTC_CONTROL - mmCRTC0_CRTC_CONTROL` or `mmDCP1_GRPH_CONTROL - mmDCP0_GRPH_CONTROL`.
- `*_BASE_IDX` values must remain consistent with lower-level register access helpers that combine a base-index/aperture selector with the register offset.

Observed direct include consumers in this source tree include:

- `sources/linux/drivers/gpu/drm/amd/display/dc/dce120/dce120_timing_generator.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dce120/irq_service_dce120.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/hwss/dce120/dce120_hwseq.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dce120/dce120_resource.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dce120/hw_translate_dce120.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dce120/hw_factory_dce120.c`
- `sources/linux/drivers/gpu/drm/amd/amdgpu/gmc_v9_0.c`

## Risks And Edge Cases

- A wrong register offset can direct MMIO reads or writes to the wrong display block, causing blanking, missed interrupts, incorrect color programming, bad surface addresses, or hangs.
- A wrong `_BASE_IDX` can route an otherwise correct offset through the wrong register aperture/base, which is especially risky because almost every visible macro here uses the same base index value.
- The generated templates are repetitive. Copy/generator drift between pipe 0, pipe 1, and later pipes would break offset-delta assumptions used by generic resource and timing-generator code.
- The chunk begins and ends mid-template. Automated analysis that assumes every visible `*_BASE_IDX` has its offset in the same chunk, or every `DCP*` block is complete, will be wrong for this line range.
- Reserved DCRX/ZCAL registers have no semantic field names here. Consumers should treat them as hardware-reserved address slots unless another specification or chunk assigns meaning.
- Display pipe macros cover sensitive register families: surface addresses, PTE/DVMM control, cursor addresses, timing generator control, update locks, and interrupt status/control. Incorrect sequencing in consumers is not visible in this header but can produce hardware-visible failures.
- Since these are macros rather than typed constants, the compiler cannot validate block membership, register access permissions, offset monotonicity, or consistency with the paired shift/mask header.

## Unresolved Cross-Chunk References

- `mmDCRX_PHY_MACRO_CNTL_RESERVED16`, the offset paired with line 2499, is immediately before this chunk.
- The `dce_dc_dispdec` address-block comment and earlier global display decoder, DPRX/DPHY, and DCRX control registers are outside this range.
- The `DCP2` block continues after line 5109 with the rest of the DCP2 graphics, CSC, LUT, cursor, DVMM, and counter registers.
- Later pipe instances (`LB2`, `DCFE2`, `CRTC2`, `FMT2`, and beyond) are outside this chunk, so full pipe symmetry cannot be verified here.
- The matching shift/mask definitions that describe bitfields for these offsets are in separate headers and are not visible in this chunk.
- Runtime meaning is determined by display-core consumers and hardware documentation; this header slice does not show register access ordering, locking, polling conditions, or valid value ranges.
