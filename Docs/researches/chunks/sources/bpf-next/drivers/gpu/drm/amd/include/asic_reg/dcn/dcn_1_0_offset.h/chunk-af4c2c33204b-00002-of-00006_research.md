## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_1_0_offset.h`

This chunk is a generated-style MMIO register offset header for AMD DCN 1.0 display hardware. It contains only `#define` constants mapping symbolic register names to numeric offsets, grouped by hardware `addressBlock` comments and repeated per pipeline instance. Its purpose is to give DRM/AMDGPU display code stable symbolic names for programming HUBP/HUBPREQ/HUBPRET, cursor, DPP, scaler, color-management, and perfmon registers.

Important visible symbol families:
- `mmHUBPREQ1/2/3_*`: hub prefetch/request registers for display pipe instances 1-3. Visible groups include surface addresses, meta addresses, flip/frame pacing, TTU/QoS, VM aperture/page-table/context registers, blanking/destination geometry, vblank/nominal timing parameters, cursor settings, and memory power control/status.
- `mmHUBPRET1/2/3_*`: hubp “read line” / prefetch-return control and interrupt/status registers.
- `mmCURSOR1/2/3_*`: per-pipe hardware cursor control, surface address, size, position, hotspot, stereo, and power registers.
- `mmHUBP2/3_*`: HUBP front-end surface/viewport/request-size/clock/debug registers for additional pipes.
- `mmDPP_TOP0/1/2/3_*`, `mmCNVC_CFG*`, `mmCNVC_CUR*`, `mmDSCL*`, `mmCM*`: DPP sub-blocks for display pipe processors, including pixel-format conversion, cursor color conversion, scaler coefficients/mode/line buffer, and a very large color-management block with CSC matrices, gamut remap, input/output gamma LUTs, HDR multiplier, range clamp, denorm control, and CM memory power controls.
- `mmDC_PERFMON9` through `mmDC_PERFMON14`: perf counter/control blocks attached to HUBP/DPP instances.
- Every register also has a companion `*_BASE_IDX` define, uniformly `2` in this chunk, suggesting the register accessor layer uses both offset and index metadata.

Configuration/layout notes:
- `// addressBlock:` and `// base address:` comments are the main structural metadata. The numeric register values are absolute block-relative offsets used by the driver; the comments document the originating hardware block instance.
- Instance numbering is systematic: `HUBPREQ2`, `CURSOR3`, `DPP_TOP1`, `CM2`, etc. Much of the file is templated repetition with different numeric offsets.
- The chunk begins mid-line (`fine mmHUBPREQ1_DST_AFTER_SCALER_BASE_IDX 2`), so this is clearly a partial view rather than a complete header.

Dependencies and integration role:
- This header depends only on the C preprocessor, but it is meant to be included by low-level AMD display driver code that performs register read/write programming against DCN 1.0 hardware.
- It acts as ABI-adjacent hardware description data: changing values or names would directly affect register programming correctness.
- The large `CM*` and `DSCL*` groups indicate this header supports color pipeline, scaling, and timing programming paths, while `VM_*` and surface address registers support scanout memory mapping and flips.

Risks:
- This file appears machine-generated and highly repetitive; the primary risk is silent misuse of the wrong instance/block define rather than algorithmic bugs.
- Repeated misspellings like `PREFETCH_SETTINS` and `CURSOR_SETTINS` are part of the exported symbol surface here; consumers must use the exact typoed names.
- Because only offsets are present, correct use depends on external knowledge of field masks/shifts and block selection; offset-only mistakes can compile cleanly but program the wrong register.
- Power-control/status registers are interleaved through multiple blocks, so sequencing bugs in consumers are plausible even though not visible here.

Study notes:
- Read this header as a register map, not logic. The useful approach is to track by block family (`HUBPREQ`, `DSCL`, `CM`) and by pipe index.
- The most semantically rich part of this chunk is the `CM*` region: it exposes the full color pipeline stages in register form, including matrix transforms, LUT programming, HDR multiplier, clamp, and output control.
- For scanout/flip paths, the core registers to anchor on are the `DCSURF_*ADDRESS*`, `SURFACE_CONTROL`, `FLIP_CONTROL*`, `SURFACE_INUSE*`, and `VM_CONTEXT0_*` families.
- For scaling paths, focus on `DSCL*_SCL_*`, `RECOUT_*`, `MPC_SIZE`, and line-buffer/power-control registers.

