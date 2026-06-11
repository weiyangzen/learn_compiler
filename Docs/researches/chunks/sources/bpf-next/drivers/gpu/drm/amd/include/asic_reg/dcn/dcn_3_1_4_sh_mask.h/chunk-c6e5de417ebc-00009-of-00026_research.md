## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_4_sh_mask.h`

This chunk is a generated-style AMD DCN 3.1.4 register bitfield header. It defines C preprocessor constants for register field shifts and masks, using the pattern:

- `REGISTER__FIELD__SHIFT`
- `REGISTER__FIELD_MASK`

No functions, types, includes, or executable logic are visible. The file is ABI/hardware-interface relevant because these constants encode exact bit layouts for display engine MMIO registers.

Important visible register groups:

- `HUBPREQ2_*` / `HUBPREQ3_*`: hub pre-request surface, VM, prefetch, flip, timing, cursor, DMDATA, TTU/QoS, and memory power fields.
- `HUBPRET2_*` / `HUBPRET3_*`: hub pre-transform control, read-line reporting, vblank/read-line interrupts, and memory power state.
- `CURSOR0_2_*` / `CURSOR0_3_*`: cursor enable/configuration, surface address high/low, size, position, hotspot, stereo offset, DMDATA, QoS, and cursor memory power.
- `DC_PERFMON8_*` / `DC_PERFMON9_*`: display performance counter configuration, state, count values, interrupt status/ack, and read selectors.
- `HUBP3_*`: HUBP3 surface format, tiling, viewport, request-size, blank/reset/status/timeout/underflow, clocks, debug, and measurement-window fields.
- `DPP_TOP0_*`: DPP clock gating, soft reset, CRC values/control, and host-read rate control.
- `CNVC_CFG0_*`: converter pixel format, format control, FP bias/scale, color keying, alpha LUT, pre-dealpha/realpha, pre-CSC matrices, coefficient format, and pre-degamma.
- `CNVC_CUR0_*`: converter cursor control and cursor palette/FP scale-bias fields.
- `DSCL0_*`: scaler coefficient RAM, scaling mode/taps/ratios/init values, overscan, recout/MPC size, line buffer control, memory power, and output buffer control.
- `CM0_*`: color management bypass/update, post-CSC, gamut remap matrices, bias, gamma correction LUT/control, and RAM A/B region parameters.

Dependencies are implicit: consumers must use these constants with matching DCN 3.1.4 register address definitions and register read/modify/write helpers elsewhere. The visible chunk itself has no local dependency declarations.

Integration role: this header is the low-level contract between AMD display driver code and DCN hardware registers. Higher-level display code can program surfaces, flips, cursors, scaling, color conversion, gamma, clocks, interrupts, perf counters, and power states by applying these masks/shifts to 32-bit register values.

Risks and gotchas:

- Bit positions are hardware ABI: incorrect masks or shifts can cause display corruption, hangs, missed interrupts, bad memory accesses, or power-state bugs.
- Many blocks are near-identical across instance suffixes `2`, `3`, `8`, `9`, and `0`; copy/paste or generation drift would be hard to spot manually.
- Address fields are split low/high with high masks often `0x0000FFFFL`; callers must assemble addresses consistently.
- Status/clear pairs such as underflow, VM fault, flip, vblank, and perf interrupts need careful write semantics in consuming code.
- The chunk starts and ends mid-file, so full header guards, includes, earlier/later register fields, and generation provenance are not visible here.

Study notes: read this file as data, not behavior. The most useful way to study it is by grouping macros by address block, then tracing where those register names are consumed in AMD DC HUBP/DPP/color/scaler code. Fields containing `TMZ`, `VMID`, `DCC`, `UNDERFLOW`, `TIMEOUT`, `INT`, `CLEAR`, and `MEM_PWR` are especially important for correctness and debugging.
