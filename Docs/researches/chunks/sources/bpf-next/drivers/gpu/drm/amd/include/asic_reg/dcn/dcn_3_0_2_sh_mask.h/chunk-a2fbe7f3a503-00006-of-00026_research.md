## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_2_sh_mask.h`

This chunk is a generated-style AMD DCN 3.0.2 register bitfield header. Its purpose is to expose `__SHIFT` and `__MASK` macros for MMIO register fields so display driver code can pack, extract, and update hardware control words without hardcoding bit positions.

Important visible symbol groups:
- `HUBPRET3_*` and `HUBPRET4_*`: hubp return/read-line/interrupt and memory-power controls, including vblank/read-line interrupt state, DET/DMROB/PIXCDC power gating, and read-line window reporting.
- `CURSOR0_3_*` and `CURSOR0_4_*`: hardware cursor control, surface address, hotspot/position, stereo offsets, DMDATA sideband payload, QoS, and cursor memory power state.
- `DC_PERFMON9_*` and `DC_PERFMON10_*`: per-pipe perf counter selection, counter state, counted-value type, interrupt ack/status, and perfmon readout controls.
- `HUBP4_*` / `HUBPREQ4_*`: surface format, tiling/address config, viewport geometry, request sizing, TTU/QoS timing, VM aperture/L1 TLB controls, flip state, in-use surface tracking, prefetch/vblank/flip timing, and memory power for request-path memories.
- `DPP_TOP0_*`, `CNVC_CFG0_*`, `CNVC_CUR0_*`, `DSCL0_*`, `CM0_*`: display pipe processor top-level clock/reset/CRC, format conversion, cursor composition, scaler coefficients and timing, and extensive color-management/gamma/gamut LUT programming.

Dependencies visible from the file shape:
- Consumers need companion register-address headers; this file only gives field masks/shifts, not register offsets.
- Driver code likely relies on shared bitfield helpers/macros to combine values with these constants.
- Naming is instance-specific (`*_3`, `*_4`, `PERFMON9`, `PERFMON10`, `DPP_TOP0`), so callers must pair the right field macros with the matching hardware block/register definition.

Integration role:
- This header is part of the hardware-description layer for the AMD DRM display engine.
- It acts like an ABI boundary between generated ASIC register metadata and handwritten driver logic in HUBP/HUBPREQ/HUBPRET, cursor, DPP, scaler, and color-management programming paths.
- The exposed fields map directly to behavior that affects memory access scheduling, flips, interrupts, clock gating, power gating, scaling, pixel conversion, and LUT-based color processing.

Risks:
- Pure macro interface means no type safety; mixing a mask/shift from the wrong register or wrong instance will still compile.
- Instance-heavy duplication increases maintenance and review risk when updating support across similar blocks.
- These definitions drive timing-, memory-, and power-sensitive hardware state; wrong values can cause underflow, bad flips, missed interrupts, or corrupted output.
- As a partial chunk, it should not be treated as a complete inventory of all DCN 3.0.2 fields.

Study notes:
- Read this file as grouped by `// addressBlock:` comments; that is the best clue to hardware submodule boundaries.
- `__SHIFT` gives bit position; `__MASK` gives the field bitmask already aligned.
- The most behaviorally important clusters in this chunk are the request/timing fields in `HUBPREQ4_*`, power/interrupt fields in `HUBPRET*` and `DSCL0_*`, and the LUT/color pipeline fields in `CM0_*` and `CNVC_CFG0_*`.
- For reverse-mapping driver behavior, look for code that writes these families together: surface config + address + flip + TTU on HUBP/HUBPREQ, then CNVC/DSCL/CM for the pixel-processing path.
