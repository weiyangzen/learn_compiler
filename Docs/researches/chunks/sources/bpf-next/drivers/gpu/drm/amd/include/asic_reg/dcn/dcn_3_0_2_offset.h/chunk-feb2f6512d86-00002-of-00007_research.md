## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_2_offset.h`

This chunk is a generated MMIO register-offset map for AMD DCN 3.0.2 display hardware. It contains only `#define` constants, no logic, and serves as the numeric source of truth for register addresses used by display driver code. The visible span covers the end of `HUBP2`, then full/large portions of `HUBP3`-`HUBP5`, plus `DPP0`-`DPP2` blocks. `addressBlock` comments and `base address` annotations segment the register file by hardware sub-block.

Important symbol families:
- `mmHUBP{2..5}_*`: HUBP surface/configuration registers such as `DCSURF_*`, viewport start/dimension, request sizing, clock control, VM/page config, and debug/measurement windows.
- `mmHUBPREQ{2..5}_*`: request-path registers for surface pitch/addressing, meta surfaces, flip/in-use tracking, TTU/QoS, VM aperture/TLB, prefetch, blank/vblank/flip timing parameters, cursor settings, DRQ limits, and memory power control.
- `mmHUBPRET{2..5}_*`: return/read-line control, interrupt, status, and power registers.
- `mmCURSOR0_{2..5}_*`: per-pipe cursor control, address, hotspot, stereo, power, and `DMDATA_*` registers.
- `mmDC_PERFMON{8..12}_*`: per-block performance counter/control registers.
- `mmDPP_TOP{0..2}_*`, `mmCNVC_CFG{0..2}_*`, `mmCNVC_CUR{0..1}_*`, `mmDSCL{0..1}_*`, `mmCM{0..1}_*`: display pipe processing blocks for format conversion, cursor colorization, scaler control, and extensive color-management programming.
- Every register is paired with `*_BASE_IDX`, uniformly `2` in this slice, which is likely used by shared register-access macros/tables to choose the MMIO base window.

Dependencies and integration role:
- This header depends only on the C preprocessor, but semantically depends on matching bitfield/mask headers and register access code elsewhere in the AMD display stack.
- Consumers will use these offsets to program hardware blocks by name instead of raw literals; the consistent suffix patterns (`_HIGH`, `_C`, `_CNTL`, `_STATUS`, `_LUT_*`, `_MEM_PWR_*`) help other code compose register sequences for primary/chroma planes, power gating, LUT uploads, and timing tuning.
- The visible DPP/CM sections expose the programming surface for color transforms: pre-CSC, post-CSC, gamut remap, gamma correction (`GAMCOR`), blend gamma (`BLNDGAM`), shaper LUTs, and 3D LUTs.

Risks visible from the chunk:
- This file is highly repetition-heavy and index-sensitive; a single bad offset or misnumbered instance would silently target the wrong hardware register.
- The per-instance naming scheme mixes several axes: block number (`HUBP3`), sub-block (`HUBPREQ3`), and lane/plane variants (`_C`, `_HIGH`), which is easy to misuse in handwritten code.
- Power-control/status registers appear throughout many blocks; incorrect pairing between functional programming and power state sequencing is an obvious integration hazard.
- The chunk is partial: it starts mid-definition and ends truncated at `#defi`, so any study or tooling based only on this excerpt must treat it as incomplete.

Study notes:
- Read this as a register taxonomy, not executable code. The main value is understanding block boundaries and repeated per-pipe layout.
- The most structurally important pattern is replication by pipeline index: the same logical register families recur for `2`, `3`, `4`, `5` on HUBP-side and `0`, `1`, `2` on DPP-side, with different offsets.
- If tracing driver behavior, group accesses by `addressBlock` comment first; that maps much better to hardware function than scanning individual macro names.
- For color/display research, the densest areas in this chunk are `HUBPREQ*` timing/QoS controls and `CM*` LUT/gamut/shaper/3D LUT registers.
