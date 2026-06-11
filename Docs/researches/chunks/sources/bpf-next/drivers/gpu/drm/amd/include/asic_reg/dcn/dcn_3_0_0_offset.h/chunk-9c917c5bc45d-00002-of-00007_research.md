## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_0_offset.h`

This chunk is a register-offset map for AMD DCN 3.0.0 display hardware. It contains only `#define` constants, not behavior: symbolic MMIO register names like `mmHUBP2_DCSURF_SURFACE_CONFIG` map display pipeline blocks to fixed offsets, with companion `*_BASE_IDX` values. The visible portion covers repeated per-instance register banks for HUBP/HUBPREQ/HUBPRET/CURSOR blocks (`2` through `5`), DC performance monitors (`DC_PERFMON8` through `DC_PERFMON12`, with the tail of `7`), and DPP pipeline blocks for `DPP0` and part of `DPP1`.

Important symbol families:
- `mmHUBP*_*`: hubp surface/viewport/request sizing/clock/vm config registers for display plane fetch.
- `mmHUBPREQ*_*`: surface addresses, flip state, TTU/QoS, VM aperture, prefetch, vblank/flip timing, cursor delivery, memory power control.
- `mmHUBPRET*_*`: prefetch/return path control and read-line monitoring.
- `mmCURSOR0_*_*`: cursor surface address, size, position, hotspot, stereo, DMDATA, and cursor memory power state.
- `mmDPP_TOP*_*`, `mmCNVC_CFG*_*`, `mmDSCL*_*`, `mmCM*_*`: display pipe processor control, format conversion, scaler, and color-management blocks, including large LUT/gamma/shaper/3DLUT register ranges.
- `mmDC_PERFMON*_*`: per-block performance counter/control registers.

Configuration structure is encoded by naming and comments:
- `// addressBlock:` comments identify hardware sub-blocks.
- `// base address:` comments show each replicated instance’s register window origin.
- Suffix conventions matter: `_HIGH` for upper address bits, `_C` for chroma/secondary plane variants, `_STATUS` vs `_CTRL`, `_INDEX`/`_DATA` for LUT programming interfaces.

Dependencies and integration role:
- This header is meant to be consumed by AMD DRM/DC display driver code that performs register reads/writes; it likely pairs with separate mask/shift headers for bitfields and with register access helpers elsewhere in the tree.
- It is ABI-relevant in the hardware sense: these constants must match the ASIC register layout exactly or display programming breaks.
- The repeated block structure suggests higher-level code can use instance-specific register tables/macros to program multiple planes and DPPs uniformly.

Risks visible from the chunk:
- This file is highly copy-patterned and likely generated; manual edits would be error-prone.
- Misusing adjacent families such as `HUBP*` vs `HUBPREQ*`, or `*_ADDRESS` vs `*_ADDRESS_HIGH`, would silently target the wrong register.
- The uniform `*_BASE_IDX 2` values in this chunk imply dependence on an external register addressing convention; incorrect interpretation there could break MMIO access.
- Because this is a partial chunk, full instance coverage and any aliasing/guard macros outside this range cannot be assessed here.

Study notes:
- The strongest pattern is per-instance replication: `HUBP2`/`3`/`4`/`5`, `DPP0`/`1`, and matching perfmon blocks.
- Address progressions are regular, which helps when tracing driver code that computes per-pipe register groups.
- For display bring-up/debug, the most operationally important clusters in this chunk are surface address/flip registers, scaler registers, color-management LUT registers, and perfmon counters.
- Treat this as data, not logic: the key research task is mapping these names to the driver code paths that program planes, cursor, scaling, color transforms, and performance monitoring.
