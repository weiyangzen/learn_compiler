## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_0_offset.h`

Partial generated-style AMD DCN 3.5 register-offset header. This chunk contains only `#define` constants mapping symbolic register names to numeric offsets plus matching `*_BASE_IDX` selectors, with comments grouping constants by hardware `addressBlock` and base address.

Important visible register groups:

- `PWRSEQ0/1`: panel power sequencing, GPIO power-sequence controls, backlight PWM controls, delay/reference divider registers.
- `DSC_TOP0..3`, `DSCCIF0..3`, `DSCC0..3`: Display Stream Compression control, config/status, PPS config `0..22`, error metrics, rate buffer fullness, memory power, debug bus rotation.
- `DC_PERFMON19..22` and `DC_PERFMON3`: perf counter/perf monitor control, state, counter value low/high registers attached to DSC/writeback blocks.
- `DWB_*`: display writeback top and color-processing registers, including frame capture/window controls, CRC, overflow, soft reset, gamut remap matrices, OGAM LUT, RAMA/RAMB region programming.
- `DCHVM_*`: display virtual memory / RIOMMU-related controls and status.
- `DP_STREAM_ENC0..3`, `APG0..3`, `DME6..9`, `VPG6..9`, `DP_SYM32_ENC0..3`, `DP_DPHY_SYM320/321`, `DP_LINK_ENC0/1`: HPO DisplayPort stream/link/PHY/audio/video packet generator register offsets.
- `MPCC0..3`: MPC compositor plane-combine control registers such as top/bottom select, OPP ID, gains, background color, memory power, and status.
- `MPCC_OGAM0..3`: per-MPCC output gamma LUT, RAMA/RAMB region/slope/base/end/offset programming, and gamut remap matrices.
- `MPC_*`: MPC global configuration begins at the end of the chunk; `regMPC_CRC_RESULT_AR...` is cut off by the chunk boundary.

Configuration pattern: most display-core blocks in this chunk use `*_BASE_IDX 2`; MPC/MPCC blocks switch to `*_BASE_IDX 3`. Offsets are hexadecimal register indices, not typed variables or functions.

Dependencies are implicit: this header is meant to be included by AMDGPU/DCN register access code and paired with separate mask/shift headers or register-list macros. The constants likely feed macro-based MMIO accessors, so names and numeric values are ABI/binary-tooling relevant for hardware programming.

Integration role: this file is a low-level hardware map for DCN 3.5. Higher-level driver code should not derive these addresses itself; it should reference these symbolic names so per-ASIC register tables remain centralized.

Risks and notes:

- Manual edits are high risk: a wrong offset or base index can program unrelated display hardware.
- The chunk starts and ends mid-file, so surrounding include guards, generation metadata, and remaining MPC constants are not visible.
- `regAPG1_APG_PACKET_CONTROL` appears twice with the same value `0x3707`; identical macro redefinition is usually benign but suggests generated duplication worth preserving/validating against the source register database.
- Repeated blocks differ mainly by instance number and base address; compare instance deltas carefully when auditing generated output.
- Study this as a register map, not as executable logic: the meaningful structure is in block grouping, instance numbering, offset continuity/gaps, and `BASE_IDX` domains.
