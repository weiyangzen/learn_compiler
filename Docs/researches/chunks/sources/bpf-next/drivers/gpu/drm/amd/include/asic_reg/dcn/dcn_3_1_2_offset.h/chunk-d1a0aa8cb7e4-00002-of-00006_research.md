## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_2_offset.h`

This chunk is a generated register-offset map for AMD DCN 3.1.2 display hardware. It contains only preprocessor constants: `reg...` macros give register offsets, `..._BASE_IDX` macros tag the register bank index, and `// addressBlock` comments group registers by hardware IP block and per-instance base address. There is no executable logic here; its purpose is to provide stable symbolic addresses for low-level display driver code.

Important visible symbol families:
- `HUBP*` and `HUBPREQ*`: per-pipe surface, VM, TTU/QoS, blanking, prefetch, flip, and bandwidth/delivery programming. Examples include `regHUBP1_DCSURF_SURFACE_CONFIG`, `regHUBPREQ1_DCN_GLOBAL_TTU_CNTL`, `regHUBPREQ*_VBLANK_PARAMETERS_*`, `regHUBPREQ*_FLIP_PARAMETERS_*`, `regHUBPREQ*_NOM_PARAMETERS_*`.
- `HUBPRET*`: read-line / return-path control and status, e.g. `regHUBPRET1_HUBPRET_READ_LINE_STATUS`.
- `CURSOR0_*`: hardware cursor surface address, position, hotspot, stereo, memory power, and DM data control.
- `DC_PERFMON*`: per-block performance counter and monitor registers such as `PERFCOUNTER_CNTL`, `PERFMON_LOW`, `PERFMON_HI`.
- `DPP_TOP*`, `CNVC_CFG*`, `CNVC_CUR*`, `DSCL*`, `CM*`: display pipe processor programming for format conversion, cursor colorization, scaling, CRC, color space conversion, gamut remap, gamma/blend-gamma, shaper LUTs, and 3D LUT state.
- Repetition is systematic across instances: `0/1/2/3` for HUBP/HUBPREQ/HUBPRET/CURSOR/DC_PERFMON blocks, and `0/1/2` for DPP-side blocks in this chunk.

Dependencies and integration role:
- This header depends on matching driver code elsewhere to actually read/write MMIO registers; by itself it is purely declarative.
- The `addressBlock` and `base address` comments show how instances are laid out (`0x0`, `0x370`, `0x6e0`, `0xa50`, etc.), but the exported macros already encode the final per-instance register offsets.
- In practice this kind of header is typically paired with separate mask/shift headers and register accessor macros, but those files are not visible in this chunk.
- ABI/binary-tooling relevance is high: these constants define the numeric contract between compiled driver code and the hardware register map.

Risks visible from the chunk:
- Instance mix-ups are easy because blocks are nearly identical except for numeric suffixes (`HUBPREQ1_*` vs `HUBPREQ2_*`).
- The simultaneous presence of `addressBlock` base comments and already-offset `reg...` values creates room for accidental double-applying an instance base in consuming code.
- `_BASE_IDX` is uniformly `2` in this chunk; if consuming code interprets that semantically, silent misuse is possible because the meaning is not documented here.
- Because this is generated data, manual edits would be brittle and likely overwritten.
- The chunk is partial: no file header, include guard, provenance comment, or later register ranges are visible.

Study notes:
- Read this file as a hardware taxonomy, not as logic: identify the pipeline stages by prefix (`HUBP` fetch, `HUBPREQ` request scheduling, `CURSOR`, `DPP_TOP`, `CNVC`, `DSCL`, `CM`).
- The repeated per-instance layout is the main pattern worth learning; once one instance is understood, the others are mostly address-offset replicas.
- For reverse-mapping driver behavior, start from a register prefix used by the code under study, then use adjacent macros here to understand the surrounding programming model for that block.
