# Chunk Research: chunk_dc6d0e9829f5_0013

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_12_0_sh_mask.h`
Line range: 29840-32339

## Scope

This chunk is a generated AMD DCE 12.0 register shift/mask header slice. It exports C preprocessor constants only: register field `__SHIFT` values and corresponding `_MASK` values. There are no functions, structs, runtime branches, or direct MMIO accesses in this chunk. The APIs are the macro names consumed by AMDGPU display code to construct, extract, or update bitfields for DCE display frontend, underlay/video, scaler, color management, display clock/frontend control, perf counters, DMIF, blender, and CRTC video timing blocks.

The slice starts in the middle of `FMT5_FMT_BIT_DEPTH_CONTROL` masks and ends in the middle of `CRTCV0_CRTCV_EXT_TIMING_SYNC_INTERRUPT_CONTROL`.

## Exported Macro Families

- `FMT5_*` tail constants cover formatter dither, clamp, CRC, side-by-side stereo, and 4:2:0 hblank early-start fields. The first visible lines are only the final FRC-selection masks for `FMT5_FMT_BIT_DEPTH_CONTROL`; their matching shifts and earlier masks are before this chunk.
- `UNP0_*` constants cover the underlay plane block: graphics enable/control, luma/chroma tiling parameters, swap/crossbar selection, primary/secondary/top/bottom surface addresses and high-address bits, pitch, source offsets, start/end coordinates, update control, outstanding request limit, in-use surface address readback, DVMM PTE behavior, PTE arbitration, graphics interrupt status/control, stereosync flip, flip control, CRC, line-buffer gap, and hardware rotation.
- `LBV0_*` constants cover the line buffer/video block: data format, memory control/status, desktop height, vline/vline2 ranges and counters, interrupt masking, vline/vblank status, sync reset select, black/keyer color fields, buffer level/urgency/status, and no-outstanding-request status.
- `SCLV0_*` constants cover video scaler programming: coefficient RAM selection and tap data, scaler mode/tap/control registers, manual/automatic replication, horizontal and vertical filter control/ratio/init fields for luma and chroma, viewport start/size, overscan, mode-change detection/masking, and bottom-field filter init fields.
- `COL_MAN0_*` constants cover color-management programming: update gating, input/output CSC controls and matrix coefficients, prescale, denorm clamp ranges, regamma LUT indexing/data/write masks, regamma curve A/B start/slope/end/region fields, FIFO error reporting, input gamma LUT access/autofill, input gamma controls/black-white offsets, degamma control, and gamut remap coefficients.
- `DCFEV0_*` constants cover display frontend video clock/reset and memory power controls: frontend and DMIFV clocks, soft reset, DMIFV memory power control/status, generic memory power control/status, luma/chroma flush, and misc flags.
- `DC_PERFMON11_*` constants cover display performance counter control: counter enable/clear/start/stop/mode/status/select fields, state, perfmon global controls, and counter value high/low readback fields.
- `DMIFV_PG0_DPGV0_*` and `DMIFV_PG0_DPGV1_*` constants cover two DMIF video page groups/pipes. Both include arbitration controls, watermark masking, urgency, DPM, stutter and non-LPTCH stutter control, NB P-state change control, repeater programming, and pre-processor checks.
- `BLNDV0_*` constants cover video blender control, alpha/multiplication controls, format conversion, update control, underflow interrupt, update lock, and register update status.
- `CRTCV0_*` constants begin the video CRTC block: horizontal/vertical timing totals, blanks, sync A/B fields, vertical-total min/max/control and interrupt status, DTM test, trigger A/B controls, force-count, flow control, stereo, AV sync, CRTC enable/blank/interlace/status/readback/count/snapshot/update controls, test pattern generation, master update locks/mode, MVP in-band fields, stop gating, update interrupts, overscan/blank/black colors, vertical interrupt 0/1/2, CRC windows/data, and external timing sync controls/interrupts.

## Control Flow and Programming Model

The file has no executable control flow. The operational flow is encoded by the register group semantics exposed through the macros:

- Update/lock fields such as `UNP0_UNP_GRPH_UPDATE`, `SCLV0_SCLV_UPDATE`, `COL_MAN0_COL_MAN_UPDATE`, `BLNDV0_BLNDV_UPDATE`, `BLNDV0_BLNDV_V_UPDATE_LOCK`, `CRTCV0_CRTCV_UPDATE_LOCK`, `CRTCV0_CRTCV_DOUBLE_BUFFER_CONTROL`, and `CRTCV0_CRTCV_MASTER_UPDATE_LOCK` imply staged programming where software writes multiple fields, controls when they latch, and polls or reads update status.
- Interrupt/status fields follow the usual enable/status/clear/type pattern. Examples include UNP graphics interrupts, LBV vline/vblank status, blender underflow, CRTC vertical interrupts, v-total/update interrupts, and external timing sync loss/signal interrupts.
- Address and pitch fields in `UNP0_*` imply a surface setup sequence: configure format/tiling/swizzle, program luma/chroma addresses and high address bits, set pitch/offset/window coordinates, then request or observe update completion.
- Scaler and color manager fields imply table/coefficient programming sequences: select coefficient/LUT index, write data, control write masks or modes, then use update controls to latch.
- CRTC timing fields imply a timing-generator setup sequence with totals/blanks/syncs, optional test/stereo/trigger modes, color fallback registers, CRC selection/windowing, and external timing sync.

## State Represented

The macros describe hardware state bit layouts. State categories visible in this chunk include:

- Pixel format, tiling, address translation, bank/pipe/tile split, endian and channel crossbar state for the underlay plane.
- Framebuffer address state for luma/chroma and primary/secondary/top/bottom surfaces, including low and high register halves.
- Pending/current update state, in-use address readback, interrupt status bits, CRC current/last values, and hardware rotation.
- Line-buffer memory size, vline/vblank counters, buffer fill/urgency/no-request status, keyer and black-color values.
- Scaler coefficients, scale ratios, initial phases, viewport geometry, overscan extents, mode-change detection, and replication modes.
- Color pipeline matrices, clamp/prescale ranges, gamma/regamma LUT contents, gamut remap matrix values, FIFO error flags, and gamma mode controls.
- Clock, soft-reset, memory power, flush, and perf counter state for display frontend and DMIFV sub-blocks.
- DMIF arbitration, watermark, stutter, DPM, NB P-state, and repeater controls for two video pipes.
- Blender enable/update/underflow state.
- CRTC timing, sync, trigger, stereo, counter, snapshot, lock, CRC, color, test pattern, vertical interrupt, and external timing synchronization state.

## Dependencies and Consumers

This header depends only on the C preprocessor and the surrounding generated ASIC register-header convention. It is expected to be included with companion DCE 12.0 address headers and consumed by AMDGPU display code that uses register helper macros to combine an address, a field shift, and a mask.

Important external dependencies are not defined in this chunk:

- Register addresses for these names are in adjacent `dce_12_0` register offset headers, not in this `_sh_mask.h` slice.
- Enumeration meanings for multi-bit values such as format, depth, tiling mode, stutter mode, interrupt type, CRC select, sync polarity, and frame-rate fields are not documented here.
- Read/write semantics, latch timing, write-one-to-clear behavior, and power-domain prerequisites must come from display driver logic or hardware documentation.

## Risks

- The chunk boundaries split register definitions. A consumer or merger that treats this chunk alone as complete would miss earlier `FMT5_FMT_BIT_DEPTH_CONTROL` shifts and the final `CRTCV0_CRTCV_EXT_TIMING_SYNC_INTERRUPT_CONTROL__CRTC_EXT_TIMING_SYNC_INT_TYPE_MASK` at line 32340.
- Because the file is generated, manual edits would be high risk. Incorrect shift/mask constants can silently corrupt unrelated hardware fields.
- Several register families encode status and clear bits next to enable/type bits. Downstream code must preserve unrelated bits and respect write-clear semantics when using these masks.
- Address, pitch, and tiling masks expose only bit positions, not alignment or valid value constraints. Misprogramming these fields can produce display corruption, memory faults, or hangs.
- Power, clock, reset, flush, and DMIF arbitration fields interact with active display pipelines. Correct sequencing depends on code outside this header.
- Repeated luma/chroma and pipe0/pipe1 register patterns are easy to confuse because names differ only by suffixes such as `_L`, `_C`, `DPGV0`, and `DPGV1`.

## Unresolved Cross-Chunk References

- Lines before 29840 contain the `FMT5_FMT_BIT_DEPTH_CONTROL` comment and all visible shift definitions for the FRC-selection masks that appear at this chunk start.
- Lines after 32339 contain the final mask for `CRTCV0_CRTCV_EXT_TIMING_SYNC_INTERRUPT_CONTROL` and continue with more `CRTCV0_*` timing, static-screen, and 3D-structure fields.
- Earlier chunks likely define the rest of formatter instance 5 and preceding display blocks. Later chunks are needed to complete the CRTC video block and to determine whether additional repeated CRTC/LBV/SCLV/COL/UNP instances follow.
- Companion address-definition headers and driver source are required to map these field macros to actual MMIO offsets and to understand runtime programming sequences.
