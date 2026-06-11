## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_2_sh_mask.h`

Partial chunk of an AMD DCN 3.1.2 ASIC register shift/mask header. It defines preprocessor constants for bit positions (`__SHIFT`) and bit masks (`_MASK`) used by DRM/AMD display code to program memory-mapped hardware registers. The visible region is entirely declarative: no functions, types, includes, or executable logic.

Important symbol groups:

- `DC_PERFMON19`, `DC_PERFMON20`, `DC_PERFMON21`, `DC_PERFMON22`: performance monitor counter control/status fields, including event selection, counted value type, run/stop gating, counter overflow/interrupt status/ack bits, high/low counter value fields, and read selectors.
- `DSCC1_*` and `DSCC2_*`: Display Stream Compression controller fields. These cover DSC PPS configuration registers, slice geometry, picture dimensions, rate-control thresholds, QP ranges, buffer fullness counters, error counters, interrupt status/enables, and memory power controls.
- `DSCCIF1_*` and `DSCCIF2_*`: DSC input-interface configuration, including underflow recovery/status, pixel format, component depth, dimensions, and double-buffer update pending state.
- `DSC_TOP1_*` and `DSC_TOP2_*`: DSC top-level clock/debug control fields.
- `HPO_TOP_*`: high-performance output clock gating/test-clock and IO enable controls.
- `DP_STREAM_MAPPER_CONTROL0..3`: maps DP streams to link targets.
- `AFMT5_*`: HDMI audio formatter fields for audio packets, IEC 60958 channel-status words, audio infoframes, CRC/test ramp controls, status bits, source selection, and memory power.
- `DME5_*`, `DME6_*`: metadata engine controls and memory power fields.
- `VPG5_*`, `VPG6_*`: generic packet, ISRC, MPEG info, frame/immediate update controls, conflict/lock status, and packet memory power fields.
- `DP_STREAM_ENC0_*`, `APG0_*`, `DP_SYM32_ENC0_*`: DP stream encoder, audio packet generator, and 32-symbol DP encoder controls, including clocking, muxing, FIFO status, video MSA data, SDP/GSP transmission controls, and reset/status fields.

Dependencies are implicit: these macros are meant to be consumed by AMD display register access helpers elsewhere, likely paired with register address definitions from adjacent ASIC headers. The naming convention encodes block instance, register name, and field name, allowing shared bitfield helper macros to compose register writes without hard-coded numeric literals in driver logic.

Integration role: this file is ABI/binary-tooling-relevant in the hardware-interface sense. Values here must exactly match the DCN 3.1.2 hardware register specification; callers rely on these constants to set or extract fields from 32-bit MMIO registers. The repeated instance patterns show how one logical programming model is replicated across DSC, perfmon, VPG, DME, and DP/HPO hardware instances.

Risks:

- Bit position or mask errors would silently program the wrong hardware field, affecting display bring-up, DSC compression, audio packet generation, perf monitoring, or power management.
- Many fields are status/ack/clear bits; confusing status masks with acknowledge/clear masks can cause missed interrupts or stuck status.
- Several blocks are repeated with only instance-number changes, so copy/paste or generated-data drift is a realistic maintenance hazard.
- The chunk begins and ends mid-file, including a truncated final `#define`, so file guards, includes, earlier definitions, and later constants are not visible here.

Study notes: treat this as generated or spec-derived register metadata, not hand-authored driver behavior. To understand usage, search for exact prefixes like `DSCC1_DSCC_PPS_CONFIG`, `DP_SYM32_ENC0_`, `AFMT5_`, or `DC_PERFMON22_` in the driver code and inspect the register write/read helper macros that combine `_MASK` and `__SHIFT`.
