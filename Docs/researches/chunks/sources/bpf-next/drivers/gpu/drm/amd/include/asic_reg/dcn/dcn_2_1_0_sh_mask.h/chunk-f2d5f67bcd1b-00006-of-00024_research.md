## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_1_0_sh_mask.h` (chunk)

Purpose: this chunk is a generated-style register-field mask header for AMD DCN 2.1.0 display hardware. It defines `__SHIFT` and `__MASK` macros for MMIO register bitfields, so driver code can pack/unpack register values without hardcoding bit positions.

Important symbols/configuration:
- `HUBPREQ3_*` and `HUBPRET3_*` cover HUBP request/return path tuning: cursor request offsets, ref/pixel timing ratios, VM/PTE/metadata timing, read-line interrupts, and memory power control/status.
- `CURSOR0_3_*` defines hardware cursor programming for one pipe: enable/mode, address high/low, size/position/hotspot, stereo offsets, destination offset, cursor memory power, and `DMDATA_*` sideband payload/QoS/status.
- `DC_PERFMON10_*` and `DC_PERFMON11_*` expose perf-counter selection, run/stop control, interrupt status/ack, and counter value registers for different display subblocks.
- `DPP_TOP0/1_*`, `CNVC_CFG0/1_*`, `CNVC_CUR0/1_*`, `DSCL0/1_*`, and `CM0_*` define the display pipe processor programming surface:
  - DPP top-level clocking, soft reset, CRC, host read control.
  - CNVC pixel-format conversion, expansion/bypass/clamp, keying, alpha LUT.
  - Cursor composition controls inside CNVC.
  - DSCL scaling coefficients, tap counts, ratios/init values, overscan, line buffer, OBUF, and memory power states.
  - CM color management: ICSC, gamut remap, degamma/blend gamma/shaper/3D LUT programming, HDR coefficients, memory power, and debug access.

Dependencies:
- Direct dependency is only the C preprocessor; this file contains constants, not code.
- Semantically it depends on matching register-address definitions for the same blocks and on caller code that applies masks/shifts when reading/writing registers; those counterparts are not visible in this chunk.
- The repeated instance suffixes (`0`, `1`, `3`, `10`, `11`) show this header is meant to be consumed by per-pipe/per-block driver code rather than standalone tooling.

Integration role:
- This is hardware-interface source, effectively part of the driver’s ABI with the ASIC register map.
- It standardizes bitfield layout across HUBP, DPP, scaler, cursor, color-management, and perf-monitor paths, enabling low-level display bring-up, tuning, CRC/debug capture, and power management.
- The file clearly follows block/instance templating: same register schema repeated for DPP0 and DPP1, which is important for code generation or macro-based register tables.

Risks:
- High risk of misuse because names are extremely repetitive across blocks and instances; mixing `*_0` vs `*_1`, `PERFMON10` vs `PERFMON11`, or `HUBPREQ3` vs `HUBPRET3` would silently target the wrong field.
- No type safety: masks are plain integer macros, so width/shift mistakes compile cleanly.
- Power-control/status fields are especially error-prone because many bits differ only by resource name (`LUT`, `LB_G*`, `SHAPER`, `HDR3DLUT`, etc.).
- This chunk is only a partial file view, so field coverage is incomplete and consumers may rely on related definitions outside the excerpt.

Study notes:
- Read by `addressBlock` comment boundaries; each block maps to a hardware IP region.
- Treat `__SHIFT`/`__MASK` pairs as canonical field metadata; any pack/unpack helper should derive values strictly from both.
- The DPP/CNVC/DSCL/CM sequence reflects the display processing pipeline order: format conversion, cursor blend, scaling, then color management.
- The large `CM0_*` section is the densest area: it contains multiple LUT families (`DGAM`, `BLNDGAM`, `SHAPER`, `3DLUT`) plus per-channel region tables, so it is the likeliest place for programming-sequence and indexing bugs.

