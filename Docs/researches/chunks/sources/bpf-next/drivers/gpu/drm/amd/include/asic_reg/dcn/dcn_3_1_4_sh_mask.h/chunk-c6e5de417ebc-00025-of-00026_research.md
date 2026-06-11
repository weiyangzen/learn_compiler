## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_4_sh_mask.h`

This chunk is a generated-style AMD DCN 3.1.4 register shift/mask header. It contains only preprocessor constants mapping hardware register fields to bit shifts and masks; there are no functions, structs, includes, or executable logic visible. The chunk starts mid-definition and ends mid-definition, so it is only a partial view.

Important symbol families visible:

- `MPC_RMU0_*` and `MPC_RMU1_*`: RMU shaper and 3D LUT fields. These define shaper LUT offsets, segment counts, RAM A/B start/end controls, LUT index/data registers, 30-bit LUT data, read/write control, output normalization, offsets, and scales.
- `DC_PERFMON22_*` and `DC_PERFMON23_*`: display performance monitor control/status fields, including event selection, counter state, interrupt status/ack bits, high/low counter value readout, run enable, restart, and clock enable fields.
- `AFMT5_*`: HDMI audio formatter fields for VBI packets, audio packet control, audio infoframes, IEC 60958 channel status words, CRC test/control/result, ramp test controls, status, source selection, and memory power.
- `VPG9_*`: video packet generator fields for generic packet access/data, frame/immediate update controls and pending bits, lock/conflict status, memory power, ISRC data access, and MPEG infoframe fields.
- `DME9_*`: dynamic metadata engine control and memory power fields, including metadata enable, stream type, double-buffer status/clear, missed transmission status/clear, and memory low-power state.
- `HPO_TOP_*` and `DP_STREAM_MAPPER_CONTROL[0-3]`: high-performance output clock gating, IO enable, and DisplayPort stream-to-link target selection.
- `ABM0_*` through `ABM3_*`: adaptive backlight management blocks. These repeat per instance and define PWM ambient/user/target/current/final/minimum duty levels, ABM enable/control, sample rates, register locks, ACE slope/offset/threshold controls, histogram/luma statistics, bin/result registers, and master locks.

Integration role: this file is hardware ABI glue for AMD display code. Driver register-access helpers can combine each `__SHIFT` and `_MASK` macro to pack, update, or decode MMIO register fields without hard-coding bit positions at call sites. The address block comments show the constants are grouped by display hardware blocks, but the actual register addresses are not visible in this chunk.

Dependencies are implicit: this chunk defines constants for other AMD DRM/DCN source to consume. No direct C dependencies are visible here. It likely pairs with address-definition headers and register helper macros elsewhere, but that is not shown in the provided source.

Risks and review notes:

- The file is highly repetitive and likely generated; manual edits are risky because one wrong bit position or mask silently misprograms hardware.
- Some names intentionally contain doubled wording such as `WRITE_EN_MASK_MASK` and `PERFCOUNTER_OFF_MASK_MASK`, reflecting field names that themselves include `MASK`.
- Register fields include status/ack/clear bits; treating those like ordinary writable state in consumers can cause missed interrupts or stale status.
- Per-instance blocks (`ABM0`-`ABM3`, `MPC_RMU0`/`1`) are mostly identical; copy-paste drift is the main thing to audit if comparing hardware revisions.
- The chunk boundaries are not syntactically complete: the first visible line lacks `#define`, and the final `ABM3_DC_ABM1_ACE_THRES_12...` definition is truncated.
