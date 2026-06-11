## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_1_offset.h`

This chunk is a generated-style AMDGPU DCN 3.2.1 register offset header. It contains only C preprocessor `#define`s mapping display hardware register symbolic names to numeric register offsets plus matching `*_BASE_IDX` macros. There are no functions, types, control flow, includes, or field masks visible here.

Important symbol groups visible:

- `regHUBP2_*`, `regHUBPREQ2_*`, `regHUBPRET2_*`, `regCURSOR0_2_*`: HUBP pipe 2 surface, request, return, cursor, flip, prefetch, TTU/QoS, VM, memory power, and status registers.
- Equivalent pipe 3 groups: `regHUBP3_*`, `regHUBPREQ3_*`, `regHUBPRET3_*`, `regCURSOR0_3_*`.
- DPP pipeline groups for instances 0 through 3:
  - `regDPP_TOPn_*`: DPP control, soft reset, CRC, host read.
  - `regCNVC_CFGn_*`: pixel format, format control, color keying, pre-CSC coefficients, degamma/alpha.
  - `regCNVC_CURn_*`: cursor color/control conversion registers.
  - `regDSCLn_*`: scaler/filter ratios, taps, recout/MPC sizing, line buffer, memory power.
  - `regCMn_*`: color management, post-CSC, gamut remap, gamma correction LUT RAM A/B, HDR multiplier, coefficient format, debug.
- MPC groups:
  - `regMPCC0_*` through `regMPCC3_*`: blender/compositor plane selection, gains, background color, power, status.
  - `regMPC_*` and vupdate lock-set registers: global MPC clock/reset/CRC/pending/lock configuration.
  - Partial `regMPCC_OGAM0_*`: output gamma LUT, region, gamut remap registers.

Configuration pattern: most DCB/HUBP/DPP registers in this chunk use `*_BASE_IDX 2`; MPC/MPCC/OGAM registers use `*_BASE_IDX 3`. Comments annotate address blocks and base addresses, but the macros themselves provide the register index values used by driver register access code.

Dependencies are implicit: this file is meant to be included by AMD display driver code and paired with register access macros plus likely separate mask/shift headers. It is not useful alone because bitfield definitions and write/read helpers are not present in the chunk.

Integration role: this is hardware ABI data. Higher-level DCN code can refer to stable symbolic names instead of hard-coded numeric offsets when programming display planes, cursors, scaling, color conversion, gamma, blending, CRC, memory power, VM aperture, and flip timing.

Risks: any incorrect offset or `BASE_IDX` can cause reads/writes to the wrong MMIO register, producing display corruption, hangs, power-state bugs, or hard-to-debug timing failures. Gaps and nonmonotonic section ordering appear intentional, so automated cleanup or renumbering would be dangerous. The chunk begins and ends mid-file, so include guards, license text, complete generated context, and later `MPCC_OGAM1` definitions are not visible.

Study notes: treat this as generated register-map source rather than hand-authored logic. When tracing behavior, start from a higher-level AMDGPU DCN function that uses one of these `reg*` symbols, then pair the offset with the corresponding mask/shift definition to understand actual bit semantics.
