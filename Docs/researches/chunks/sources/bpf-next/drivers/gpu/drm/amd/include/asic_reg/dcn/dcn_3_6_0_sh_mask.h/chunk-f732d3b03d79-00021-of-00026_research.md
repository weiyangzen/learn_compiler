## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_6_0_sh_mask.h`

This chunk is a hardware register bitfield mask/shift header for AMD DCN 3.6 display blocks. It contains only preprocessor constants, mapping register field names to bit positions and masks for HDMI, HPO DisplayPort stream encoders, audio packet generators, metadata engines, video packet generators, and DP SYM32 encoders.

Important visible symbol families:

- `HDMI_TB_ENC_*`: HDMI test/encoder CRC, encryption, mode, FIFO status, and CRC result fields.
- `DP_STREAM_ENC{0,1,2}_*`: HPO DP stream encoder clock control, input mux, audio source mux, FIFO/ramp-adjuster controls, and spare registers.
- `APG{0,1,2}_*`: audio packet generator reset, enable, stream ID, debug audio generation, packet source selection, audio CRC, status, memory power, and spare fields.
- `DME{6,7,8}_*`: metadata engine control and memory power fields, including DB pending/taken/clear/disable and missed-transmission status/clear bits.
- `VPG{6,7,8}_*`: video packet generator generic packet access/data, frame/immediate update controls for generic packets 0-14, lock/conflict status, memory power, ISRC data, and MPEG info packet fields.
- `DP_SYM32_ENC{0,1,2}_*`: DP symbol encoder enable/reset/status, video FIFO, MSA double buffering/data words, pixel format, SDP/GSP packet controls, audio SDP controls, metadata packet control, VBID, stream enable/status, panel replay, CRC, symbol count, memory power, and spare fields.

Dependencies are not explicit in the chunk: there are no includes, types, functions, or structs shown. The macros are intended to be consumed by AMD DRM display register access code that combines `__SHIFT` and `_MASK` values with MMIO read/modify/write helpers.

Integration role is register ABI definition. These constants are the contract between driver code and DCN 3.6 display hardware, so correctness affects binary-level hardware programming rather than C ABI. The repeated `{0,1,2}` instances show per-engine register layouts using the same field geometry across multiple HPO DP stream/SYM32 encoder pipelines.

Risks:

- A wrong mask or shift silently programs the wrong hardware bits.
- Many duplicated register layouts differ only by instance number, so mechanical copy errors are hard to detect by review.
- Several fields appear status/ack/clear-like, for example `*_CLR`, `*_CLEAR`, `*_PENDING`, `*_DONE`, and `*_ACK`; caller code must know write semantics from hardware documentation.
- The chunk starts and ends mid-file, including a truncated initial macro name and a cut-off final `DP_SYM32_ENC2...` definition, so file-level guards, generation comments, and complete register coverage are unavailable here.
- Constants use `L` suffixes; consumers should treat them as 32-bit register masks despite host C type width differences.

Study notes: read this file as generated register metadata, not algorithmic code. The key pattern is `REGISTER__FIELD__SHIFT` plus `REGISTER__FIELD_MASK`; driver code typically shifts a value into position and masks it before writing. For orientation, group fields by hardware block first (`APG`, `DME`, `VPG`, `DP_STREAM_ENC`, `DP_SYM32_ENC`), then by instance number.
