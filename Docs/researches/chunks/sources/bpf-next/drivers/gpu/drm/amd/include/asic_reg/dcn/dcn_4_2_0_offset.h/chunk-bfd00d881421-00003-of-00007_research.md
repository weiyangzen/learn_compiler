## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_2_0_offset.h`

This chunk is a generated-style AMD DCN 4.2.0 register-offset header. It defines C preprocessor macros mapping display hardware register names to numeric offsets, plus paired `_BASE_IDX` macros. The visible region covers parts of HUBP/HUBPREQ/HUBPRET/CURSOR blocks and DPP pipeline instances 0 through part of 3.

Important symbol families:

- `regHUBPREQ2_*`, `regHUBPRET2_*`, `regCURSOR0_2_*`, `regDC_PERFMON8_*`: tail of HUBP instance 2 request/return/cursor/perfmon register offsets.
- `regHUBP3_*`, `regHUBPREQ3_*`, `regHUBPRET3_*`, `regCURSOR0_3_*`, `regDC_PERFMON9_*`: HUBP instance 3 surface, VM, flip, timing, cursor, memory power, and perfmon offsets.
- `regDPP_TOP{0,1,2,3}_*`: DPP control, soft reset, CRC, and host-read control registers.
- `regCNVC_CFG{0,1,2,3}_*`: converter configuration, pixel format, fixed-point bias/scale, color keying, pre-CSC matrices, coefficient format, degamma/realpha.
- `regCM_CUR{0,1,2,3}_*`: cursor color/matrix controls inside color-management cursor blocks.
- `regDSCL{0,1,2,3}_*`: scaler/filter/tap control, viewport/output sizing, line buffer, memory power, EASF, sharpening, and LUT-related offsets.
- `regCM{0,1,2,3}_*`: color-management control, post-CSC matrices, gamma correction LUT/RAM A/RAM B region controls, HDR multiplier, histogram, debug, and memory power offsets.
- `regDC_PERFMON10_*` through `regDC_PERFMON12_*`: DPP perfmon counter registers for DPP instances 0-2.

Every visible register has a paired `_BASE_IDX` set to `2`. The comments provide address-block names and base addresses, but the macro values themselves are compact register indices such as `0x0879`, `0x0d69`, or `0x1106`.

Dependencies are purely preprocessor-level: this header exposes constants for other AMDGPU/DC display code to include when building register tables or issuing MMIO register accesses. No functions, types, includes, conditionals, or executable logic are visible in this chunk.

Integration role: this file is ABI/binary-tooling relevant because these numeric offsets bind driver source code to hardware register layout. Higher-level register access macros likely combine these `reg*` constants with field masks/shifts from companion headers, but those companions are not visible here.

Risks and gotchas:

- The chunk begins and ends mid-file, so surrounding include guards, licensing, generation metadata, and remaining definitions are unavailable.
- Any wrong offset or `_BASE_IDX` silently targets the wrong hardware register.
- Many blocks are repeated per instance with regular naming; copy/paste or generator drift could affect only one instance.
- Sparse gaps in offset sequences are visible and should not be “filled in” manually without the hardware source data.
- Names encode hardware block topology; renaming can break downstream macro composition even if numeric values stay unchanged.

Study notes: read this as a hardware register map, not hand-written application logic. Track patterns by instance number: HUBP/HUBPREQ instance 3, DPP pipeline instances 0-3, and perfmon instances 8-12. For any behavioral understanding, pair these offsets with the corresponding mask/shift headers and the driver code that writes registers.
