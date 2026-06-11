## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_5_offset.h`

This chunk is a generated-style AMD DCN 3.1.5 register offset header. It defines C preprocessor symbols mapping named display hardware registers to numeric offsets, paired with `*_BASE_IDX` macros selecting a register base index. The visible content is data-only: no functions, structs, includes, guards, or bitfield masks appear in this slice.

Important visible register groups include:

- `regCM2_*` and `regCM3_*`: color-management pipeline registers for gamma correction, blend gamma, shaper LUTs, 3D LUTs, HDR multiplier, dealpha, coefficient format, memory power control/status, and test debug access.
- `regDPP_TOP2_*`, `regDPP_TOP3_*`: DPP control, soft reset, CRC values/control, and host read control.
- `regCNVC_CFG3_*`, `regCNVC_CUR3_*`: DPP3 conversion, pixel format, color keying, pre-CSC matrices, cursor color/control.
- `regDSCL3_*`: scaler coefficient RAM, scale ratios/init values, overscan, recout/MPC sizing, line buffer, output buffer, and scaler memory power controls.
- `regMPCC0_*` through `regMPCC3_*`: MPC compositing pipe controls, selection, gains, background color, update lock, memory power, and status.
- `regMPC_*`: MPC global clock/reset/CRC/perfmon, pending status, vupdate lock sets, DWB mux, OCSC output mux/denorm/CSC, and RMU shaper/3D LUT resources.
- `regMPCC_OGAM0_*` through `regMPCC_OGAM3_*`: per-MPCC output gamma LUT RAM A/B regions and gamut remap matrices.
- `regABM0_*`: adaptive backlight/PWM and luma histogram/control registers; the chunk ends mid-ABM define.

Dependencies are implicit C preprocessor consumers elsewhere in the AMDGPU display driver. The paired `regX` and `regX_BASE_IDX` convention is meant for register access helpers that need both an offset and a base-address table index. In this chunk, DPP/CNVC/DSCL/CM blocks use base index `2`, while MPC/MPCC/OGAM/OCSC/RMU/ABM blocks use base index `3`.

Integration role is hardware address binding: these constants are part of the driver’s ABI with the display engine MMIO register layout. Exact hex values are semantically important and should be treated as generated hardware data, not ordinary tunable configuration.

Risks: a wrong offset or base index can direct reads/writes to unrelated hardware registers, causing display corruption, failed modesets, bad power sequencing, or misleading diagnostics. The repetitive names make copy/paste errors hard to spot. This chunk also starts and ends mid-file, so include guards, generator metadata, and adjacent register ranges are not visible.

Study notes: the file is organized by `// addressBlock` comments with visible base-address annotations. Repeated RAM region registers follow predictable ranges such as `REGION_0_1` through `REGION_32_33`; MPCC instances show regular offset spacing, and OGAM instances repeat the same LUT/remap layout per instance. Treat this header as a register map reference: pair it with the matching mask/shift header and the call sites that populate DCN register tables to understand actual field programming.
