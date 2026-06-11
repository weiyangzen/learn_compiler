## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_0_sh_mask.h`

This chunk is a generated-style AMD DCN 3.5 register bitfield header. It defines C preprocessor constants for register field shifts and masks, using the naming pattern `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. The visible range is data-only: no functions, structs, includes, or executable logic appear here.

Important symbol groups visible:

- `MPCC_OGAM3_*`: output gamma RAM region fields and MPCC gamut remap controls. These define LUT offset, segment count, coefficient format, gamut remap mode/current state, and remap matrix coefficient fields split into paired 16-bit A/B register fields.
- `MPC_*`: MPC clock/reset, CRC, pending status, muxing, output denorm clamps, output color-space conversion, and performance monitor controls. Repeated `MPC_OUT0` through `MPC_OUT3` groups expose per-output mux, flow/rate control, denorm, and CSC fields.
- `DC_PERFMON22_*` and `DC_PERFMON23_*`: performance counter/perfmon register fields, including event selection, run/stop control, interrupt state/ack bits, high/low counter readback, and counter state selectors.
- `AFMT5_*`: audio formatter fields for HDMI/DP audio packets, audio infoframes, IEC 60958 channel status, audio CRC, ramp/test controls, status, source select, and memory power.
- `VPG9_*`: video packet generator generic packet access/data, frame/immediate update bits, lock/conflict status, memory power, ISRC packet data, and MPEG infoframe fields.
- `DME9_*`: metadata engine control and memory power fields.
- `HPO_TOP_*` and `DP_STREAM_MAPPER_CONTROL*`: high-performance output clock gating, IO enable, and DP stream-to-link target selection.
- `ABM0_*` through `ABM3_*`: repeated adaptive backlight management and PWM/luminance/histogram fields. These include ambient/user/target/current/final duty values, ABM enable/bypass, ACE slopes/thresholds, lock/update-pending bits, luma statistics, histogram bin/result registers, and sample-rate controls.
- `DPIA_MU_RBBMIF_*`: timeout and invalid-access status fields begin at the end of the chunk, but the final `DPIA_MU_RBBMIF_STATUS__RBBMIF_INVALID_ACCESS_STAT...` line is truncated.

Dependencies are implicit: consumers need matching register address definitions from the paired DCN 3.5 ASIC register headers and AMDGPU/DC register access macros that combine `*_MASK` and `*__SHIFT` values. This file itself has no visible dependency declarations in the chunk.

Integration role: this header is part of the AMD DRM display hardware abstraction. Driver code uses these constants to encode/decode MMIO register fields without hard-coding bit positions. The repeated indexed blocks map hardware instances: MPCC/output pipes, perfmon instances, AFMT/VPG/DME blocks, DP stream mapper entries, and ABM instances.

Risks:

- The chunk starts and ends mid-file, so include guards, generated provenance, adjacent register groups, and the complete `DPIA_MU_RBBMIF_STATUS` definitions are not visible.
- Constants are hardware ABI-like: changing masks or shifts would directly alter MMIO programming and can break display, audio, power, CRC, perfmon, or backlight behavior.
- Many fields use repeated names across instances with only prefixes differing; copy/paste or instance-index mistakes are easy.
- Masks with high bits such as `0x80000000L`, full-width `0xFFFFFFFFL`, and packed signed/format coefficients require correct unsigned handling by callers.

Study notes: treat this as declarative register metadata, not algorithmic code. Read related driver code by searching for a register base name such as `MPC_CRC_CTRL`, `AFMT5_AFMT_AUDIO_PACKET_CONTROL`, or `ABM0_DC_ABM1_CNTL` to see how AMDGPU field macros consume these masks and shifts.
