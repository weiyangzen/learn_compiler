# Chunk Research: chunk_61eca8a6d57b_0005

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_1_offset.h`
Line range: 10407-12999

## Scope

This chunk is a generated register-offset header slice for AMD DCN 3.5.1 display hardware. It contains only preprocessor constants: register address macros named `reg...` and paired `reg..._BASE_IDX` macros. There are no functions, structs, enums, runtime branches, or inline helpers in this range.

The slice contains 2377 `#define` lines: 1189 register-offset definitions and 1188 `_BASE_IDX` definitions. The mismatch is caused by chunk boundaries: the first line is a dangling `_BASE_IDX` for a PWRSEQ0 register defined in the previous chunk, and the last visible MPC register does not include its `_BASE_IDX` before the chunk ends.

## APIs and Exports

The exported API surface is the macro namespace used by AMDGPU/DC display register tables and register accessor helpers. Consumers include generated or hand-authored DCN resource code that builds register-list structures from macros such as `regDSCC0_DSCC_CONFIG0`, `regDP_SYM32_ENC1_DP_SYM32_ENC_VID_MSA0`, or `regMPCC_OGAM2_MPCC_OGAM_LUT_DATA`.

Macro families in this range:

- `regPWRSEQ0_*` tail and complete `regPWRSEQ1_*`: panel power sequencing, GPIO power sequencing, backlight PWM, delay, reference divider, register lock, and spare offsets. These use base index `2`.
- `regDSC_TOP{0..3}_*`, `regDSCCIF{0..3}_*`, `regDSCC{0..3}_*`: four DSC instances with top control, CIF config, core config/status/interrupt, PPS config registers `0..22`, memory power, error accumulation/status, rate buffer fullness, rate-control buffer fullness, and debug bus rotate registers. These use base index `2`.
- `regDC_PERFMON19_*` through `regDC_PERFMON22_*` plus `regDC_PERFMON3_*`: display performance monitor blocks for DSC and writeback, exposing counter control/state, perfmon control, compare/current values, and high/low counter storage. These use base index `2`.
- `regDWB_*`: one Display Writeback block, including top-level clock/reset/control/config/status registers, capture dimensions and CRC, scaler/filter/CSC coefficients, gamut remap, output gamma RAM A/B programming, memory power, and debug/error registers. These use base index `2`.
- `regDCHVM_*`: DCHVM control, debug, RIOMMU control, and status offsets. These use base index `2`.
- `regDP_STREAM_ENC{0..3}_*`: HPO DP stream encoder clock, input mux, audio, clock-ramp FIFO status/control, and spare offsets. These use base index `2`.
- `regAPG{0..3}_*`: audio packet generator control/status, packet control, audio CRC, memory power, and spare offsets. These use base index `2`.
- `regDME{6..9}_*`: DME control and memory control offsets associated with the HPO DP stream encoder groups. These use base index `2`.
- `regVPG{6..9}_*`: video packet generator generic packet access/data, frame/immediate update, generic status, memory power, ISRC access/data, and MPEG info offsets. These use base index `2`.
- `regDP_SYM32_ENC{0..3}_*`: HPO DP 32-symbol encoder control, video FIFO, MSA and pixel-format double buffering, MSA payload registers, horizontal blanking, GSP/SDP/audio/metadata packet controls, stream/VBID/panel replay/CRC, symbol count, memory power, and spare offsets. These use base index `2`.
- `regDP_LINK_ENC{0..1}_*`: HPO DP link encoder clock and spare offsets for the first two links visible in this chunk. These use base index `2`.
- `regDP_DPHY_SYM32{0..1}_*`: DP DPHY 32-symbol control/status, SAT update and VC rate controls, VC SAT/status registers, training pattern PRBS/custom payload registers, error/symbol override/counting, and CRC registers. These use base index `2`.
- `regMPCC{0..3}_*`: MPC blend/composition channel registers for top/bottom source selection, OPP assignment, control/state-machine control, update-lock selection, top/bottom gains, movable cursor/composition location, background color, memory power, and status. These use base index `3`.
- `regMPCC_OGAM{0..3}_*`: per-MPCC output gamma and gamut-remap programming surface, including LUT index/data/control, RAM A/B start/slope/base/end/offset/region controls for RGB channels, coefficient format/mode, and remap matrix coefficients A/B. These use base index `3`.
- `regMPC_*` and `regADR_*`/`regCFG_*`/`regCUR_*` prefix start: beginning of the global MPC config block with clock/reset, CRC selection/results, perfmon event, bypass background, host read, pending status, and update-lock-set registers. These use base index `3`, but the block continues after this chunk.

## Address Block Map

Major address blocks and visible line coverage:

- Lines 10407-10423: tail of `dce_dc_pwrseq0_dispdec_pwrseq_dispdec`, continuing from the previous chunk.
- Lines 10426-10457: `dce_dc_pwrseq1_dispdec_pwrseq_dispdec`, base `0x1b0`.
- Lines 10460-10984: DSC instances 0-3 and their perfmon blocks, with DSC instance bases `0x0`, `0x170`, `0x2e0`, and `0x450`; perfmon bases `0xc140`, `0xc2b0`, `0xc420`, and `0xc590`.
- Lines 10987-11232: writeback `dce_dc_wb0` top, perfmon, and DWBCP/color pipeline blocks.
- Lines 11235-11248: `dce_dc_dchvm_hvm_dispdec`.
- Lines 11251-12117: HPO DP stream/link/DPHY/SYM32 encoder blocks for stream groups 0-3, including APG, DME, and VPG sub-blocks.
- Lines 12120-12253: MPCC instances 0-3.
- Lines 12257-12974: MPCC output gamma instances 0-3.
- Lines 12977-12999: beginning of `dce_dc_mpc_mpc_cfg_dispdec`, which continues in the next chunk.

## Control Flow

There is no executable control flow. Ordering is still semantically important because it mirrors hardware address-block layout and instance replication:

- The PWRSEQ0 block is already in progress at the chunk start, then PWRSEQ1 follows as a second instance.
- DSC blocks repeat a pattern of top, CIF, core, then perfmon for instances 0-3.
- HPO DP blocks repeat per stream group: stream encoder, APG, DME, VPG, then a large `DP_SYM32_ENC` block; link encoder and DPHY blocks are visible only for the first two groups in this chunk.
- MPC/MPCC definitions switch base index from `2` to `3`; this is a visible register-space transition from display decoder/HPO blocks into MPC blocks.

## State Model

The header itself stores no mutable software state. It describes hardware state addressability:

- `_BASE_IDX` selects the register base aperture used by the AMDGPU register access layer. Lines in this chunk use base index `2` for PWRSEQ, DSC, DWB, DCHVM, and HPO DP blocks, and base index `3` for MPC/MPCC blocks.
- Register names imply stateful hardware domains: panel power/backlight sequencing, DSC compression programming and status, perf counters, writeback capture/color/gamma, virtual memory/IOMMU status, DP stream and packet generation, DP PHY training/test/CRC, MPCC blending, output gamma LUT RAM programming, gamut remap coefficients, CRC, pending status, and update locks.
- Many hardware states are double-buffered or update-gated by naming convention: `DOUBLE_BUFFER_CONTROL`, `FRAME_UPDATE_CTRL`, `IMMEDIATE_UPDATE_CTRL`, `UPDATE_LOCK_SEL`, and `*_VUPDATE_LOCK_SET*`.

## Dependencies

This chunk depends on the broader AMDGPU/DC register-generation convention:

- Symbol consumers must include this offset header together with corresponding mask/shift headers for field-level access. This chunk only gives register offsets and base indices, not bit definitions.
- Register access macros elsewhere must combine `reg...` and `reg..._BASE_IDX` correctly. The names here are not self-sufficient without the DC register access layer.
- The visible instance numbering has cross-family coupling: HPO DP stream encoders 0-3 line up with APG0-3, VPG6-9, DME6-9, and DP_SYM32_ENC0-3. That mapping is implied by naming and address order, not encoded as C data here.
- MPCC and MPCC_OGAM blocks depend on later MPC config definitions for global clocks, reset, CRC, pending status, host reads, and update-lock behavior.

## Risks

- Chunk-boundary incompleteness: line 10407 is only `regPWRSEQ0_PANEL_PWRSEQ_DELAY1_BASE_IDX`; its register offset is in the previous chunk. Line 12999 shows `regMPC_HOST_READ_CONTROL` without the paired `_BASE_IDX`, which should be in the next chunk. Any generated report or parser must merge adjacent chunks before validating one-to-one macro pairs.
- Base-index transition risk: consumers must not assume all offsets in this file chunk use the same base. The transition to base index `3` at MPCC/MPC is significant.
- Instance mapping risk: similar repeated blocks make copy/paste or generated-table mistakes hard to spot. A wrong instance number can still compile while targeting a different hardware block.
- Sparse-address risk: some families have intentional gaps, such as DSC debug registers after rate-control blocks and DP SYM32 controls around metadata/MSA/CRC areas. Code must use named macros instead of deriving offsets by arithmetic unless the generator contract explicitly permits it.
- Hardware sequencing risk: power, memory power, update-lock, gamma LUT, MSA, packet, and PHY training registers likely require ordering constraints enforced elsewhere. This header provides no sequencing guardrails.
- Reserved/spare/debug risk: `SPARE`, debug, CRC, perfmon, and error-status registers are exposed as ordinary macros. Accessing them outside supported diagnostics may have hardware-specific side effects.

## Unresolved Cross-Chunk References

- Previous chunk: full start of PWRSEQ0, including address-block comment and `regPWRSEQ0_PANEL_PWRSEQ_DELAY1`, is needed to pair with the first visible `_BASE_IDX`.
- Previous chunks: earlier file prologue, include guards, comments, and any indirect `ix...` or non-`reg...` definitions are outside this slice.
- Next chunk: the rest of `dce_dc_mpc_mpc_cfg_dispdec` after `regMPC_HOST_READ_CONTROL`, including the missing `regMPC_HOST_READ_CONTROL_BASE_IDX` and later MPC config/update-lock definitions.
- Whole-file merge: should verify that every visible register macro has a corresponding `_BASE_IDX` after accounting for the first and last partial pairs, and that repeated HPO DP and MPCC instance sets match the expected ASIC register schema.
