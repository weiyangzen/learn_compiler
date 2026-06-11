## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_1_sh_mask.h`

This chunk is a generated-style AMD DCN 3.5.1 register bitfield header. It defines `*_SHIFT` and `*_MASK` macros for packed hardware register fields, used by driver code to compose, update, or decode MMIO register values without hard-coded bit math.

Important symbol groups visible here:

- `DC_PERFMON19`, `DC_PERFMON20`, `DC_PERFMON21`: display performance monitor counter controls, states, interrupt/status fields, high/low counter value selection, run-enable start/stop selection, count-off controls, and per-counter interrupt ACK/status bits.
- `DSC_TOP3`, `DSCCIF3`, `DSCC3`: Display Stream Compression clock/config/status/PPS fields, including slice layout, PPS parameters, rate-control thresholds, range QP/BPG offsets, interrupt status enables, memory power control, and error/fullness statistics.
- `DWB_*`: Display Writeback controls for enable/clock, memory power, frame capture, crop/source/window geometry, CRC, output format/range, overflow status/counters, soft reset, HDR multiplier, gamut remap matrices, OGAM LUT control, and RAM A/B piecewise gamma region programming.
- `DCHVM_*`: host VM / RIOMMU-related display controls, clock gating, memory power, prefetch request/status, and dummy/status fields.
- `DP_STREAM_ENC0_*`, `APG0_*`, `DME5_*`, `VPG5_*`: DisplayPort stream encoder, audio packet generator, metadata engine, and video packet generator fields for clocking, muxing, packet data access, generic packet frame/immediate updates, audio CRC/status, memory power, and infoframe/ISRC data.
- `DP_SYM32_ENC0_*`, `DP_LINK_ENC0_*`, `DP_DPHY_SYM320_*`: DP 128b/132b style symbol encoder/link/DPHY fields covering stream enable, video MSA, SDP/GSP controls 0-14, audio SDP, metadata packets, VBID, CRC, memory power, VC rate/SAT allocation, training patterns, PRBS/custom symbols, error status, symbol override, and DPHY CRC config/status.

Dependencies are implicit C preprocessor consumers in AMDGPU/DC code. The macros do not include types or functions; they depend on companion register-address headers and register access helpers elsewhere to pair a register name with these masks/shifts.

Integration role: this file is ABI/binary-tooling relevant because each numeric mask and shift encodes the hardware register layout. Driver register programming, debug tools, perf counters, display compression, writeback, DP packet generation, and power-management paths can all depend on these constants matching silicon documentation exactly.

Risks and gotchas:

- The chunk begins mid-definition and ends mid-mask value, so this is only a partial view.
- Duplicate definitions appear for `DWB_OGAM_LUT_CONTROL__...`; one block includes `DWB_OGAM_LUT_READ_DBG`, then the same macro family is repeated without that field. If this is present in the real header, it may compile only because duplicate macro values match, but it is still fragile for generated-header maintenance.
- Many fields are status/ACK pairs; writing masks incorrectly could clear or acknowledge hardware events unintentionally.
- Several field names encode repeated instances (`PERFMON19/20/21`, `GSP_CONTROL0..14`, RAMA/RAMB region pairs). Copy/paste mistakes are easy and hard to detect by normal unit tests.
- All masks use 32-bit literal layouts with `L` suffix. Consumers should avoid sign-sensitive operations and should shift values before masking consistently.

Study notes: treat this file as a hardware contract, not algorithmic code. The main thing to learn is the naming convention: `REGISTER__FIELD__SHIFT` gives bit offset, and `REGISTER__FIELD_MASK` gives the packed field mask. When tracing driver behavior, search for the register base name or field name in DCN code and verify writes use both the correct instance number and the correct mask/shift pair.
