## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_0_sh_mask.h`

This chunk is a register bitfield definition header for AMD DCN 3.0.0 display hardware. It contains only preprocessor constants, pairing `__SHIFT` and `__MASK` macros for programming MMIO registers; there is no executable logic here.

Purpose and major symbol groups:
- `MPC_RMU0/1/2_*`: color-pipeline register fields for shaper LUTs and 3D LUTs. Visible groups cover shaper control, per-channel offsets/scales, LUT index/data/write-enable, RAMA/RAMB region descriptors, and 3DLUT mode/index/data/read-write control/output normalization and offsets.
- `DC_PERFMON28_*` and `DC_PERFMON29_*`: display performance monitor counter selection, run/stop control, counter state, interrupt status/ack, and 64-bit value readback split across HI/LOW registers.
- `AFMT6_*`: audio formatter fields for HDMI/DP audio packet generation, audio infoframes, IEC 60958 channel-status words, CRC/test/ramp controls, and memory power state.
- `VPG6_*`: video packet generator fields for generic packets, frame/immediate update scheduling, lock/conflict status, ISRC/MPEG info payload access, and memory power.
- `DME6_*`: display metadata engine control and memory power fields.
- `HPO_TOP_CLOCK_CONTROL`: a small HPO top-level clock-gating bit definition.
- `ABM0/1/2_*`: adaptive backlight management fields, including PWM user/ambient/current/target levels, control/lock/update cadence, ACE thresholds/slopes, histogram/luma-statistics sampling/results, and related double-buffer/lock controls.

Dependencies and integration role:
- These macros are meant to be consumed by register access helpers elsewhere in the AMD DRM DC code, typically code that packs/unpacks fields into 32-bit registers using the published shift/mask pairs.
- The file encodes ABI-like hardware contract details: field widths, positions, duplicated per-instance blocks (`RMU0/1/2`, `ABM0/1/2`, `PERFMON28/29`) that higher-level driver code must match exactly when selecting an engine instance.

Risks and sharp edges:
- The file is highly repetitive; the main failure mode is using the wrong instance prefix or mixing a `SHIFT` from one field with a `MASK` from another.
- Many fields expose only placement, not legal value ranges or enum meanings, so correctness depends on external programming guides or companion headers.
- Double-buffer, lock, pending, and power-state bits (`*_REG_LOCK`, `*_UPDATE_PENDING`, `*_MEM_PWR_*`, `*_DB_*`) imply sequencing requirements; misuse in caller code can cause stale programming or frame-boundary update bugs.
- Because this is a partial chunk, some surrounding register families and any helper macros/functions that use these definitions are not visible here.

Study notes:
- Read this as generated hardware metadata, not hand-written policy.
- The repeated patterns are the key: each hardware block instance exposes the same field layout with only the instance number changed.
- For reverse-mapping driver behavior, start from a caller that writes one of these registers and use the field names here to recover the hardware concept being programmed.
