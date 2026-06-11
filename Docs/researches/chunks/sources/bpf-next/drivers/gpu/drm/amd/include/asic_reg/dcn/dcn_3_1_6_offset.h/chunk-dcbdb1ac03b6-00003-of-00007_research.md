## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_6_offset.h`

This chunk is a generated-style AMD display hardware register-offset header for DCN 3.1.6. It contains only preprocessor constants: register offset macros named `reg...` and paired `..._BASE_IDX` macros. The visible region starts mid-file and covers DPP instance 1 tail, DPP instances 2-3, MPC/MPCC blocks, MPCC output gamma blocks, and the beginning of MPC output CSC registers.

Important symbol patterns:

- `regCNVC_CFG{2,3}_...`: converter configuration registers for pixel format, format control, floating-point bias/scale, color keying, pre-CSC coefficients, pre-degamma, and pre-realpha.
- `regCNVC_CUR{2,3}_...`: cursor registers for control, cursor colors, and FP scale/bias.
- `regDSCL{2,3}_...`: display scaler registers for filter taps, scale ratios/init values, overscan, recout/MPC sizing, line buffer format/memory, and memory power control/status.
- `regCM{2,3}_...`: color-management blocks, including post-CSC, gamut remap, gamma correction (`GAMCOR`), blend gamma (`BLNDGAM`), shaper LUTs, 3D LUT access, HDR multiplier, dealpha, coefficient format, memory power, and debug index/data.
- `regDPP_TOP{1,2,3}_...`: DPP control, soft reset, CRC values/control, and host read control.
- `regDC_PERFMON{12,13,14,15}_...`: display performance monitor control/state/counter registers.
- `regMPCC{0,1,2,3}_...`: multi-plane compositor channel selection, OPP routing, blending control/gains/background color, memory power, and status.
- `regMPC_...`: global MPC clock/reset/CRC/perfmon, vupdate lock sets, pending status, host read, DWB mux, and output mux/denorm/CSC registers.
- `regMPCC_OGAM{0,1,2,3}_...`: MPCC output gamma LUT and region registers plus gamut-remap matrix registers.

Configuration structure is conveyed by address-block comments and base indices. DPP-related blocks in this chunk use `_BASE_IDX 2`; MPC/MPCC-related blocks use `_BASE_IDX 3`. Offsets are mostly sequential within repeated hardware instances, e.g. MPCC blocks step by `0x20`, MPCC OGAM blocks step by `0x80`, and many CM register groups repeat for channels/instances.

Dependencies are implicit: this header is meant to be included by AMD DRM DCN register tables or macros that combine `reg...` offsets with separate mask/shift headers and MMIO access helpers. The chunk itself has no includes, types, functions, or runtime logic.

Integration role: it is ABI/binary-tooling-relevant because these constants define exact MMIO register addresses used by the kernel driver to program display hardware. Any consumer must use the correct register offset and base index pair for the DCN 3.1.6 ASIC revision.

Risks:

- A single incorrect offset or `_BASE_IDX` can target the wrong hardware register.
- The file is repetitive and likely generated; manual edits are high risk.
- This chunk is partial, beginning mid-definition and ending mid-line at `regMPC_OUT2_CSC_MODE`, so surrounding guards, includes, generation metadata, and remaining register definitions are not visible.
- Similar names across instances (`CM2` vs `CM3`, `OGAM1` vs `OGAM2`) make copy/paste mistakes easy.

Study notes: read by hardware block first, not linearly. Map prefixes to display pipeline stages: CNVC for conversion/cursor, DSCL for scaling, CM for color management, DPP_TOP for DPP control, MPCC/MPC for composition and output routing, OGAM for output gamma. The paired `_BASE_IDX` values are as important as the offsets when following how register access macros resolve final addresses.
