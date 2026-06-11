## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_2_offset.h`

This chunk is a generated-style AMD DCN 3.1.2 register offset header. It defines preprocessor constants mapping display hardware register names to numeric offsets plus matching `*_BASE_IDX` selector constants. The visible area covers late DPP2 registers, full/large portions of DPP3, MPC/MPCC, MPCC OGAM blocks, output CSC, and RMU color pipeline registers.

Important symbol patterns:

- `regDSCL2_*`, `regDSCL3_*`: scaler/display scaler registers for coefficient RAM, tap control, scale ratios, filter init, overscan, recout, line buffer format/memory, and output buffer memory power.
- `regCM2_*`, `regCM3_*`: color-management registers for post-CSC, gamut remap, gamma correction, blend gamma, shaper LUTs, 3D LUTs, HDR multiplier, coefficient format, dealpha, and memory power state/control.
- `regCNVC_CFG3_*`, `regCNVC_CUR3_*`: DPP3 converter/config and cursor registers, including pixel format, FP scale/bias, color keying, pre-CSC, pre-degamma, pre-dealpha/realpha, and cursor colors.
- `regDPP_TOP2_*`, `regDPP_TOP3_*`: DPP top-level control, soft reset, CRC, and host read controls.
- `regDC_PERFMON13_*`, `regDC_PERFMON14_*`, `regDC_PERFMON15_*`: performance monitor counter/control/state/value registers for DPP2, DPP3, and MPC-related blocks.
- `regMPCC0_*` through `regMPCC3_*`: MPCC composition pipe selectors, OPP routing, blending gains, background color, memory power, status, and update-lock selection.
- `regMPC_*`: global MPC control/reset/CRC, pending status, vupdate lock sets, DWB mux, output mux/denorm/CSC, and RMU controls.
- `regMPCC_OGAM0_*` through visible `regMPCC_OGAM3_*`: per-MPCC output gamma LUT, dual RAM A/B region controls, offsets, gamut remap coefficient format/mode, and matrix coefficients.

The `*_BASE_IDX` values are significant integration metadata. DPP/DPP-top/CNVC/CM/DSCL/perfmon sections shown use base index `2`, while MPC/MPCC/OGAM/RMU/output CSC sections use base index `3`. Driver register access macros likely combine these offsets with base-address tables selected by that index.

Dependencies are purely preprocessor-level: this header exposes constants consumed by AMDGPU DC register tables and accessor macros elsewhere. No functions, types, includes, conditionals, or build rules are visible in this chunk.

Integration role: this is ABI/binary-tooling-relevant hardware definition data. Correct numeric offsets are required for MMIO/register programming of display color, scaling, composition, CRC, perf monitoring, power gating, and LUT programming paths. The repeated block structure indicates hardware instances are laid out with regular spacing, but consumers should still use named constants rather than deriving offsets ad hoc.

Risks:

- A wrong offset or base index can program the wrong display register, causing display corruption, hangs, bad color conversion, failed power transitions, or misleading perf/CRC reads.
- The chunk begins and ends mid-file; surrounding include guards, earlier/later register blocks, and the completed final macro are not visible. The last line is truncated at `#defin`, so this chunk alone is not syntactically complete.
- Repeated register families are easy to mis-copy, especially between `CM2`/`CM3`, `RAMA`/`RAMB`, and `OGAM0`-`OGAM3`.
- Address comments and offsets must stay synchronized; visible comments show different hardware base addresses while offsets remain compact register indices.

Study notes:

- Treat this as generated hardware interface data, not handwritten logic.
- Study by block: DPP pipeline input/conversion/scaling/color management first, then MPC composition/output/RMU.
- Watch the naming hierarchy: `reg<block instance>_<register>` plus `*_BASE_IDX`.
- `RAMA`/`RAMB` pairs indicate double-buffered LUT/curve state.
- Matrix-style registers such as `C11_C12`, `C13_C14`, etc. encode color-space transform coefficients.
