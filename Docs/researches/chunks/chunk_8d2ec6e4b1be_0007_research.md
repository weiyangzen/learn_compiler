# Chunk Research: chunk_8d2ec6e4b1be_0007

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_12_0_offset.h`
Line range: 15222-17824

## Scope

This chunk is part of a generated AMD DCE 12.0 register-offset header. It contributes C preprocessor APIs only: `#define` constants for memory-mapped register offsets and paired `_BASE_IDX` routing indices. There are no functions, structs, executable branches, local variables, or runtime control flow in this range.

The range starts in the middle of the `dce_dc_dcio_uniphy6_dispdec` address block, at `mmDCIO_UNIPHY6_UNIPHY_MACRO_CNTL_RESERVED43`, and ends in the middle of the `azf0inputendpoint4_inputendpointind` block after the first three input-endpoint indirect offsets.

## API Surface

The exported API is a large macro namespace used by DCE/DCE120 display and audio code through register access helpers such as `RREG32`, `WREG32`, `REG_GET`, `REG_SET`, and generated register tables. Most `mm*` macros represent direct register offsets, while `ix*` macros represent indirect index-space offsets for Azalia stream and endpoint blocks.

Major macro families visible in this chunk:

- `mmDCIO_UNIPHY6_UNIPHY_MACRO_CNTL_RESERVED43` through `RESERVED159`, all with `_BASE_IDX 2`. This is a continuation of a prior `UNIPHY6` block.
- `mmDC_COMBOPHYCMREGS6_*`, `mmDC_COMBOPHYTXREGS6_*`, and `mmDC_COMBOPHYPLLREGS6_*` for Combo PHY common, per-lane TX, PLL, fuse, calibration, margin/de-emphasis, observe, and DFT offsets.
- `mmDCIO_UNIPHY8_UNIPHY_MACRO_CNTL_RESERVED0` through the rest of the `UNIPHY8` reserved macro-control range, with `_BASE_IDX 2`.
- `mmDC_COMBOPHYCMREGS8_*`, `mmDC_COMBOPHYTXREGS8_*`, and `mmDC_COMBOPHYPLLREGS8_*`, mirroring the Combo PHY 6 register shape for another PHY instance.
- `mmDSI0_*` and `mmDSI1_*` for DSI display, video mode, command mode, DMA, readback, trigger, reset, lane CRC, timer, PHY timing, BIST, interrupt, FIFO, TE, status, and power-control offsets.
- `mmDPRX_SD0_*` and `mmDPRX_SD1_*` for DisplayPort receiver stream-decode control, MSA/VBID state, stream timing, MSE, pixel format, received-status, line-number capture, deframing errors, SDP/audio metadata, measured totals, and counters.
- `mmDC_PERFMON10_*` for a display perfmon counter instance.
- `mmZCAL_*` for impedance/calibration-related global controls and fuses.
- Commented-out VGA legacy aliases for memory page and indexed VGA registers. These are deliberately not active macros in this chunk.
- `mmAZALIA_*`, `mmAZENDPOINT_*`, `mmAZROOT_*`, `mmCORB_*`, `mmRIRB_*`, `mmDMA_*`, `mmWALL_CLOCK_*`, `mmRESPONSE_*`, and `mmIMMEDIATE_*` for the Azalia/HDA controller root, command/response rings, DMA, wall clock, response, and immediate-command interfaces.
- `mmAZSTREAM0_*` through `mmAZSTREAM7_*` for Azalia output stream descriptors. Each stream repeats control/status, link-position, cyclic-buffer length, last-valid index, FIFO size/format aliases, BDL lower/upper pointers, and an LPIB alias.
- `ixAZF0STREAM0_*` through `ixAZF0STREAM15_*` for indirect Azalia FIFO/latency counters.
- `ixAZF0ENDPOINT0_*` through `ixAZF0ENDPOINT7_*` for output endpoint converter and pin-control registers, including audio widget capabilities, stream formats, channel/stream ID, GTC embedding, audio descriptors, sink info, hot-plug control, codec status overrides, LPIB, coding type, format-change, keepalive, and audio enable/interrupt status.
- `ixAZF0INPUTENDPOINT0_*` through the beginning of `ixAZF0INPUTENDPOINT4_*` for input endpoint converter and pin-control registers.

## Address Blocks

Visible block boundaries and their roles:

- Lines 15222-15457: continuation of `UNIPHY6` reserved macro-control offsets from the previous chunk.
- Lines 15458-15653: `COMBOPHY6` common, TX-lane, and PLL registers.
- Lines 15654-16173: `UNIPHY8` plus `COMBOPHY8` common, TX-lane, and PLL registers.
- Lines 16174-16473: two DSI controller instances, `DSI0` and `DSI1`, with identical register shapes and separate offset ranges.
- Lines 16474-16665: two DPRX stream-decoder instances, `DPRX_SD0` and `DPRX_SD1`, with identical register shapes and separate offset ranges.
- Lines 16666-16697: `DC_PERFMON10` and `ZCAL` direct-register blocks.
- Lines 16698-16735: VGA address-block comments only; the `#define` lines are commented out.
- Lines 16736-16967: Azalia controller direct-register blocks, including root/controller state and eight output streams.
- Lines 16968-17111: Azalia F0 stream indirect blocks 0-15, each exposing FIFO and latency counter indices.
- Lines 17112-17711: Azalia F0 output endpoint indirect blocks 0-7.
- Lines 17712-17824: Azalia F0 input endpoint indirect blocks 0-4, with endpoint 4 continuing into the next chunk.

## Control Flow

There is no executable control flow in this chunk. The effective control flow is external and data-driven: including C files select one of these macros and pass the offset/base-index pair to AMDGPU display register access helpers. Direct `mm*` offsets are consumed through MMIO helpers, while indirect `ix*` offsets are used by code that first writes an endpoint or stream index register and then reads or writes the paired data register.

The repeated instance numbering controls external iteration patterns. Driver code can map logical PHY, DSI, DPRX, Azalia stream, or codec endpoint indices to these macro names through generated tables or instance-specific register lists.

## State

This header does not own runtime state. It describes hardware state locations:

- PHY state: lane power management, TX control, margin/de-emphasis, PLL frequency/bandwidth/calibration, observe, DFT, and reserved macro-control slots.
- DSI state: controller status, video/command mode setup, DMA command/data location, readback data/type, trigger/reset controls, lane CRC/error/timer state, PHY timing, BIST, interrupts, FIFO, TE, lane status, and memory power control.
- DPRX state: stream enable/control, MSA/VBID, current line, display timer snapshots, MSE state, received-status toggles, line-number captures, deframing and FIFO errors, SDP/audio metadata, and measured totals.
- Perfmon/ZCAL state: counter registers and calibration/fuse locations.
- Azalia state: controller global registers, CORB/RIRB rings, stream descriptor state, DMA positions, wall clock, immediate command/response interfaces, FIFO/latency counters, output endpoint audio descriptors, sink/hotplug state, and input endpoint status/infoframe controls.

The `_BASE_IDX` values are part of the addressing state contract. In this chunk, most display-core direct registers use base index `2`, Azalia controller direct registers mostly use base index `0`, some stream link-position aliases use base index `1`, and indirect `ix*` constants do not have `_BASE_IDX` companions because they are offsets inside an indexed register space.

## Dependencies

This chunk depends on the rest of `dce_12_0_offset.h` for complete generated namespace continuity and on `dce_12_0_sh_mask.h` for field masks/shifts that give semantic bit layout to these offsets. It is included by DCE120 display code such as timing generator, IRQ service, hardware sequencing, GPIO translation/factory, resource setup, and some AMDGPU core paths.

The Azalia direct and indirect offsets line up with older DCE access patterns that write `mmAZALIA_F0_CODEC_ENDPOINT_INDEX` and read/write `mmAZALIA_F0_CODEC_ENDPOINT_DATA`; those index/data macros are outside this line range, so endpoint `ix*` constants in this chunk are only usable when paired with the codec endpoint indirect-access registers defined elsewhere.

The generated names also need consistency with corresponding ASIC register specifications and with neighboring AMD register headers (`dce_10_0_*`, `dce_11_*`, `dcn_*`) that expose similar Azalia and display-controller register names for other hardware generations.

## Risks

- Offset corruption risk is high despite the file being declarative: a wrong numeric offset or `_BASE_IDX` can redirect MMIO to the wrong display, PHY, DSI, DPRX, audio, or perfmon register.
- The chunk contains many repeated instance blocks. Copy/generation mistakes can be hard to detect because names differ only by instance numbers (`6`, `8`, `0`, `1`, stream/endpoint indices) and offsets often progress monotonically.
- Several active offsets are named `RESERVED` or `RFU`. External code should treat them as hardware-defined placeholders unless bit semantics are known from the matching mask header or ASIC spec.
- Some aliases intentionally share the same numeric offset, such as Azalia stream FIFO size and format registers. Naive duplicate-offset validation could flag these as errors even when the hardware exposes overlapping views.
- The commented VGA definitions are not exported macros. Code depending on `mmVGA_*` names from this block would not compile unless those names are defined elsewhere.
- `ix*` endpoint and stream offsets are not direct MMIO addresses. Using them with direct MMIO helpers instead of the appropriate indirect index/data path would address the wrong location.

## Unresolved Cross-Chunk References

- The `UNIPHY6` address block begins before line 15222. Earlier reserved entries and the active block comment are in the previous chunk.
- `UNIPHY8` and `COMBOPHY8` blocks likely mirror earlier `UNIPHY`/`COMBOPHY` instances not visible in this chunk; whole-file synthesis should compare instance numbering and offset spacing across chunks.
- Field-level meanings for all registers in this chunk are unresolved here and must be resolved from `dce_12_0_sh_mask.h` or hardware documentation.
- The Azalia codec endpoint index/data direct registers required to use the `ixAZF0ENDPOINT*` and `ixAZF0INPUTENDPOINT*` constants are defined outside this range.
- The `azf0inputendpoint4_inputendpointind` block continues after line 17824, and input endpoints 5+ are not visible in this chunk.
- File prologue guards, generated-file provenance, and any include guard termination are outside this chunk.
