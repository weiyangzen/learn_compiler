## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_4_offset.h`

This chunk is a partial view of a generated AMD DCN 3.1.4 register-offset header. It defines preprocessor constants mapping hardware register symbolic names to MMIO register offsets, with a paired `*_BASE_IDX` macro for each register. In this visible region, every base index is `2`.

Important register groups visible:

- `AZALIA_*`: display HDA/Azalia audio CRC controls/results, codec root parameters, stream index/data registers for streams 8-15, and input endpoint index/data registers for endpoints 0-7.
- `DCHUBBUB_*` and `DCN_VM_*`: display hub memory/VM configuration, framebuffer/AGP/HBM aperture locations, DCC stats, compbuf/DET control, arbitration watermarks A-D, clock/reset/status/debug, timeout detection, and VM contexts 0-15 with page-table base/start/end plus fault status/address registers.
- `HUBP{0..3}_*`, `HUBPREQ{0..3}_*`, `HUBPRET{0..3}_*`, `CURSOR0_{0..3}_*`: repeated per-plane display hub pipeline register blocks for surface config, tiling, viewport, surface addresses, flip control, prefetch/timing/QoS parameters, cursor metadata, memory power state, and read-line/interrupt status.
- `DC_PERFMON5` through `DC_PERFMON10`: performance counter/control/value registers tied to hubbub, hubp, and DPP blocks.
- `DPP_TOP0`, `CNVC_CFG0`, `CNVC_CUR0`, `DSCL0`, `CM0`: DPP0 display pipe registers for control/reset/CRC, color conversion, cursor color, scaler, color management, gamma/blend/shaper LUTs, 3D LUT, memory power, and debug.
- The chunk ends at the start of `DPP_TOP1_*`, so DPP1 coverage is incomplete here.

Dependencies are implicit: this header is intended to be included by AMDGPU/DC display code that uses symbolic `reg...` names in register read/write tables or macros. No functions, structs, includes, or include guards are visible in this chunk.

Integration role: these constants form the ABI-like mapping between driver source and DCN 3.1.4 display hardware. Higher-level DC code can use chip-family-specific register lists without hard-coding numeric offsets at call sites.

Risks:

- The file is purely macro-based, so wrong offsets compile cleanly but can program the wrong hardware register.
- Repeated per-instance blocks are regular but not identical in offset spacing; edits should be generated or mechanically verified, not hand-adjusted.
- `*_BASE_IDX` being uniformly `2` matters for register access helpers; changing it would affect address-base selection.
- This chunk starts and ends mid-file, so include guards, generation metadata, earlier/later register ranges, and any aliasing cannot be assessed from this view alone.

Study notes: read this as a register map, not behavioral code. The meaningful structure is the address-block comments plus macro naming pattern: hardware block, instance number, functional unit, register name, offset, and base index.
