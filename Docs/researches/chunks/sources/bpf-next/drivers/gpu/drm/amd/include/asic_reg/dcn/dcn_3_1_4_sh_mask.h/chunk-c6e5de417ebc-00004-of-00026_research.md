## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_4_sh_mask.h`

Partial generated-style register mask header for AMD DCN 3.1.4 display/audio hardware. This chunk contains only preprocessor `#define`s for bit-field shifts and masks; there is no executable logic, type definition, or inline helper code visible.

Purpose: expose symbolic bit positions and masks for MMIO/register programming across several display blocks: Azalia/HDA audio endpoints, audio descriptors, VGA legacy display control, DCCG clock generation, DTO/divider controls, soft reset, perfmon, and codec F2 input/output pin/converter controls.

Important symbol groups:
- `AZF0INPUTENDPOINT7_*`: input endpoint 7 Azalia codec pin capabilities, widget control, unsolicited responses, multichannel enables, HBR, channel allocation, hot-plug/audio enable, LPIB snapshots, input status, and infoframe fields.
- `AUDIO_DESCRIPTOR0` through `AUDIO_DESCRIPTOR13`: repeated descriptor layout with `MAX_CHANNELS`, `SUPPORTED_FREQUENCIES`, `DESCRIPTOR_BYTE_2`, and stereo frequency fields.
- `VGA_*`, `D1VGA_CONTROL` through `D6VGA_CONTROL`, `CRTC8_*`, `GEN*`, `ATTR*`, `DAC_*`, `SEQ8_*`, `GRPH8_*`: legacy VGA memory paging, rendering, sequencer reset, mode control, interrupt/status, surface address, cache, source select, palette/index/data register fields.
- `PHYPLL[A-E]_PIXCLK_RESYNC_CNTL`, `DPSTREAMCLK_CNTL`, `SYMCLK*`, `DTBCLK*`, `HDMICHARCLK*`, `DPPCLK*`, `DSCCLK*`: DCCG clock source, enable, resync, DTO phase/modulo, divider, and clock-gating fields.
- `DCCG_GATE_DISABLE_CNTL*`, `DCCG_SOFT_RESET`, `DISPCLK_FREQ_CHANGE_CNTL`, `DENTIST_DISPCLK_CNTL`: display clock gating, resets, ramping, and dynamic frequency scaling controls.
- `AZALIA_F2_*`: root/function/converter/pin/input-pin codec parameter and control fields, including power state, stream format, IEC 60958 channel-status override fields, speaker/channel allocation, multichannel controls, LPIB, HBR, infoframe, and pin capabilities.
- `DC_PERFMON0_PERFCOUNTER_CNTL`: begins a perf counter control definition at the chunk boundary and is incomplete in this view.

Dependencies: this header depends only on the C preprocessor. Consumers must combine these `_SHIFT` and `_MASK` constants with register read/write helpers from elsewhere. The chunk does not show address definitions, register accessor macros, include guards, or the companion register-offset header.

Integration role: these constants are ABI/hardware-contract data for AMDGPU display code. Driver code can use them to construct field values, extract status bits, and program hardware registers without hard-coded bit arithmetic. The `addressBlock` comments indicate the hardware register blocks each group belongs to.

Risks:
- The file is likely generated from hardware register specifications; manual edits risk desynchronizing the driver from silicon definitions.
- Many repeated fields differ only by endpoint, pipe, PHY, or clock index. Copy/paste mistakes are hard to spot and can silently target the wrong lane, stream, or channel.
- Some field names alias the same bit, such as interrupt and interrupt-clear fields in `DCCG_VSYNC_CNT_INT_CTRL`, so read/write semantics must come from the register spec or accessor code, not from the masks alone.
- Masks with high bits set use `L` suffix, e.g. `0x80000000L`; code should treat these as register-width values and avoid signed arithmetic surprises.
- This is a partial chunk: definitions may be continued from previous bytes and continue after the visible end, so completeness cannot be assumed.

Study notes:
- Read each symbol as `REGISTER__FIELD__SHIFT` or `REGISTER__FIELD_MASK`.
- For a field value, typical usage is `(value << FIELD__SHIFT) & FIELD_MASK`; for extraction, `(reg & FIELD_MASK) >> FIELD__SHIFT`.
- Group names map strongly to hardware domains: `AZALIA` for HDA audio codec behavior, `VGA` for legacy display, `DCCG` for display clock generation, `DTO` for digital timing oscillator/divider programming, and `PERFMON` for counters.
- The visible chunk is reference data, not policy: behavior such as safe sequencing, polling, reset order, or clock-gating constraints must be studied in the driver code that consumes these macros.
