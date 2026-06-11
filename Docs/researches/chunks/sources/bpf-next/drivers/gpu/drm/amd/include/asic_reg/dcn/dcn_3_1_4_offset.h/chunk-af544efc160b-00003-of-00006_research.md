## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_4_offset.h`

**Purpose:**  
This chunk is a generated AMD DCN 3.1.4 register-offset header. It maps display hardware register names to numeric MMIO/register offsets and companion `_BASE_IDX` constants, almost all set to `2`. The visible region covers DPP pipes 1-3, OPP/FMT/DPG/CRC blocks 0-3, ODM input blocks 0-3, and the beginning of OTG0 timing registers.

**Important Symbols / Configuration:**  
The file consists of `#define` constants only. Major visible groups:

- `regDPP_TOP{1,2,3}_*`: DPP control, reset, CRC, host-read registers.
- `regCNVC_CFG{1,2,3}_*` and `regCNVC_CUR{1,2,3}_*`: pixel format, color keying, pre-CSC, cursor, pre-degamma/realpha controls.
- `regDSCL{1,2,3}_*`: scaler coefficients, scale ratios, filter init, recout, line buffer, memory power, OBUF controls.
- `regCM{1,2,3}_*`: color-management pipeline registers including post-CSC, gamut remap, gamma correction, blend gamma, shaper LUTs, 3D LUT, HDR multiplier, memory power/status, and debug access.
- `regDC_PERFMON11` through `regDC_PERFMON14`: perf counter and perf monitor control/value registers.
- `regFMT{0,1,2,3}_*`: output formatter clamp, dither, bit depth, 420/422, stereo controls.
- `regDPG{0,1,2,3}_*`: display pattern generator controls, dimensions, colors, status.
- `regOPPBUF{0,1,2,3}_*`, `regOPP_PIPE{0,1,2,3}_*`, `regOPP_PIPE_CRC{0,1,2,3}_*`: OPP buffer, pipe control, and CRC result/control registers.
- `regDSCRM{0,1,2,3}_DSCRM_DSC_FORWARD_CONFIG`: DSC forward configuration.
- `regODM{0,1,2,3}_OPTC_*`: ODM/OPTC input selection, format, width, clock, memory config.
- `regOTG0_OTG_*`: start of timing generator horizontal/vertical timing and trigger registers.

**Dependencies:**  
This header has no visible includes, types, functions, or conditional compilation in the chunk. Its dependency is naming compatibility with other generated AMDGPU/DCN register headers that likely provide masks, shifts, register lists, or macro consumers. The comments expose hardware address-block names and base addresses, which consumers may use for validation but not programmatically here.

**Integration Role:**  
Driver code can include this file to refer to hardware registers by stable symbolic names instead of literal offsets. The repeated indexed naming pattern lets shared display code address replicated hardware pipes by selecting the correct macro set for DPP/CM/DSCL/FMT/OPP/ODM instance numbers. `_BASE_IDX` constants likely feed register-access helper macros that combine offset and register base space.

**Risks:**  

- This is ABI/hardware-interface data: wrong offsets can cause writes to unrelated display registers.
- The chunk begins and ends mid-file; the first visible line is incomplete context, and the final `regOTG0_OTG_STEREO_FORCE_NEXT_EYE_BASE_IDX` line is truncated in the prompt.
- The register ranges are highly repetitive. Manual edits would be error-prone; generation source should be preferred.
- Consumers must not assume all blocks are contiguous: visible gaps exist between some register offsets.
- All visible `_BASE_IDX` values are `2`; changing that pattern without hardware/source validation would be risky.

**Study Notes:**  

- Treat this as a declarative register map, not logic.
- The naming convention encodes block, instance, and register: e.g. `regCM2_CM_3DLUT_DATA` is CM block instance 2, 3D LUT data register.
- DPP instances 1-3 have parallel CNVC, DSCL, CM, and perfmon blocks.
- OPP/FMT/DPG/CRC instances 0-3 are grouped separately from DPP.
- ODM/OPTC and OTG registers appear later, showing this file spans multiple display pipeline stages from plane processing through output timing.
