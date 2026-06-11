## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_6_0_sh_mask.h`

Partial generated AMD DCN 3.6 register bitfield header. This chunk defines `#define` constants for register field shifts and masks, not executable logic. The visible area is focused on DisplayPort HPO stream/link/PHY blocks, DPIA microcontroller glue/status, DCHVM/DLPC control, and Azalia/HD-audio codec endpoint fields.

Important symbol groups:

- `DP_SYM32_ENC2_*` and `DP_SYM32_ENC3_*`: Symbol32 stream encoder fields for SDP/GSP packet transmission, audio SDP control, metadata packets, MSA/VBID/video stream control, panel replay, CRC, symbol counts, memory power, FIFO/reset, and pixel format.
- `DP_STREAM_ENC3_*`: HPO DP stream encoder clock/input/audio mux and FIFO status/control fields.
- `APG3_*`: audio packet generator reset/enable/debug/audio CRC/status/memory power fields.
- `DME9_*`: metadata engine control and memory power fields.
- `VPG9_*`: video/generic packet data access, frame/immediate update controls, ISRC/MPEG info fields, generic status, and memory power.
- `DP_LINK_ENC0_*`, `DP_LINK_ENC1_*`: link encoder clock/spare fields.
- `DP_DPHY_SYM320_*`, `DP_DPHY_SYM321_*`: DisplayPort PHY control/status, virtual channel rate/SAT config/status, training pattern config, PRBS seeds, custom training symbols, error status, symbol override/count, and CRC config/status.
- `DCHVM_*`: display host VM initialization, clock gating, memory power, RIOMMU prefetch/status.
- `DLPC_*`: low-power counter/control trigger fields and snapshot/value registers.
- `DPIA_MU_*`, `DPIA_GLUE_CTRL`, `DPIA_PERF_*`: DPIA port clock/reset, TPI credit status, interrupt/timeout/status, ref timing, hidden port status, IO enable, and performance counters.
- `AZALIA_F2_*`: HDA/HDMI/DP audio converter and pin-control bitfields, including stream format, digital converter status, speaker/channel allocation, multichannel controls, IEC 60958 channel-status overrides, LPIB snapshots, keepalive, and audio descriptor fields.

Dependencies and integration role: these macros are intended for low-level AMDGPU display driver register programming. Other driver code can combine `*_MASK` and `*__SHIFT` constants with register access helpers to read, write, or update individual hardware fields. The naming encodes hardware block instance and register/field identity, so the header likely pairs with address definition headers and register accessor macros elsewhere.

Risks:

- This is hardware ABI-like data: incorrect masks or shifts can silently program wrong bits and cause display, audio, power, or link-training failures.
- Many blocks are replicated by instance number (`ENC2`, `ENC3`, `DPHY_SYM320`, `DPHY_SYM321`, DPIA ports 0-3). Copy/paste or generation errors would be hard to detect by type checking.
- Some fields are status/clear/ack style, such as `*_CLR`, `*_ACK`, `*_PENDING`, and `*_STATUS`; misuse can clear hardware events or wait forever.
- Multi-bit masks require values to be shifted before masking; callers must not treat masks as unshifted field widths.
- The chunk starts and ends mid-file, so include guards, generation metadata, adjacent instances, and any surrounding conventions are not visible here.

Study notes: read this file as a register map, not as normal C logic. The recurring pattern is `REGISTER__FIELD__SHIFT` plus `REGISTER__FIELD_MASK`. Useful clusters for display bring-up are clock/reset fields, stream enable/status fields, PHY mode/lane/SAT fields, and CRC/error counters. For debugging DP audio, the visible Azalia, APG, SDP audio, and DPIA credit/status groups are the most relevant.
