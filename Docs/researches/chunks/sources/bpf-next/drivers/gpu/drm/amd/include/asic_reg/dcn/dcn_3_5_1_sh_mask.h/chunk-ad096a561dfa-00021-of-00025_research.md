## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_1_sh_mask.h`

This chunk is part of an AMDGPU DCN 3.5.1 ASIC register field mask/shift header. It contains preprocessor `#define`s mapping hardware register fields to bit shifts and masks, used by display driver code to construct, update, and decode MMIO register values without hard-coding bit positions.

Important visible symbol families:

- `MPCC_OGAM3_*`: output gamma RAM region definitions and gamut remap coefficient/mode fields for MPCC OGAM instance 3. Repeated `C11_C12`, `C13_C14`, etc. macros expose packed 16-bit matrix coefficients for A/B coefficient banks.
- `MPC_*`: Multi-Plane Compositor control fields, including clock gating, soft reset, CRC selection/results, perfmon event enable, bypass background color, DPP/OPP/MPCC pending status, muxing, flow control, denorm clamp fields, and output CSC coefficient banks for outputs 0-3.
- `DC_PERFMON22_*` and `DC_PERFMON23_*`: display perfmon counter control/status/value fields. These define event selection, increment mode, run enable, interrupt status/ack, counter state selectors, high/low value registers, and read selectors.
- `AFMT5_*`: audio formatter instance 5 fields for HDMI/DP audio packet layout, infoframes, IEC 60958 channel status, CRC, ramp/test controls, FIFO overflow, audio source selection, and memory power state.
- `VPG9_*`: Video Packet Generator instance 9 fields for generic packet data access, frame/immediate update controls, pending bits, generic status/conflict handling, memory power, ISRC, and MPEG infoframe fields.
- `DME9_*`: metadata engine control and memory power fields, including requestor ID, engine enable, stream type, double-buffer pending/taken flags, missed transmission status, and low-power state selection.
- `HPO_TOP_*` and `DP_STREAM_MAPPER_CONTROL[0-3]`: high-performance output clock gating, IO enable, and DisplayPort stream-to-link target fields.
- `ABM0_*` through `ABM3_*`: Adaptive Backlight Management/PWM fields repeated per instance. These cover ambient/user/target/current/final/min duty levels, ABM enable and auto-update controls, frame-sampled update rates, register locks, ACE slopes/offsets/thresholds, histogram/luma statistics, sample rates, bin shift metadata, histogram result registers, and master locks.
- `DPIA_MU_RBBMIF_*`: timeout and invalid-access status/control fields for a DPIA management unit RBBM interface.
- `AZCONTROLLER1_*`: begins HD-audio CORB pointer fields, but the chunk ends mid-definition.

Dependencies are implicit: this header depends on C preprocessing and downstream AMD display register helper macros that combine `*_MASK` and `*__SHIFT` definitions. There are no functions, types, includes, or runtime logic visible in this slice.

Integration role: this is low-level ABI/binary-tooling-relevant hardware metadata. Driver code can use these macros to write exact bitfields to DCN 3.5.1 display/audio/backlight/perfmon registers. The repeated instance prefixes, such as `MPC_OUT0` through `MPC_OUT3`, `ABM0` through `ABM3`, and `DC_PERFMON22/23`, indicate generated per-block register layouts for multiple hardware instances.

Risks and gotchas:

- The chunk starts and ends in the middle of the header, so header guards, includes, generation comments, and complete macro sets are not visible.
- A single wrong mask or shift would cause silent hardware misprogramming; these constants should be treated as generated register-spec data, not hand-maintained logic.
- Many fields are packed into shared 32-bit registers; callers must preserve unrelated bits when updating individual fields.
- Several status/ack/clear fields share registers with readable status bits, so write semantics likely matter in caller code.
- Lock and pending fields in ABM/VPG/MPC areas suggest double-buffered update protocols; writes may need sequencing around frame boundaries.

Study notes: read this file alongside the matching `dcn_3_5_1_offset.h` or register offset header and the AMD display register access helpers. The naming pattern is consistent: `REGISTER__FIELD__SHIFT` gives the right shift, and `REGISTER__FIELD_MASK` gives the unshifted field mask in register position.
