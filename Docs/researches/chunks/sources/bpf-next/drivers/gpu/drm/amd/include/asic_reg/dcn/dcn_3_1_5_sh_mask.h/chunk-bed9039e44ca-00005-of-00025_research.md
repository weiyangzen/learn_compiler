## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_5_sh_mask.h`

This chunk is a generated-style AMD DCN 3.1.5 register field header. It contains `#define` constants for bit shifts and masks used to pack, unpack, and modify memory-mapped display engine registers. The visible scope is mostly display hub pipeline instances 2 and 3, plus DPP0 color/scaler/color-management blocks.

Important symbol groups:

- `HUBPREQ2_*` / `HUBPREQ3_*`: hub request surface fetch programming for planes 2 and 3. These cover surface pitch, VMID, primary/secondary surface and meta addresses, DCC/TMZ controls, flip control, flip interrupts, in-use address reporting, TTU/QoS timing, VM aperture/TLB control, prefetch/vblank/flip/nominal timing parameters, cursor timing, and request memory power controls.
- `HUBP3_*`: HUBP3 surface configuration, tiling, viewport, request size, blank/reset/underflow/timeout control, clock gating/status, VMPG config, and measurement window controls.
- `HUBPRET2_*` / `HUBPRET3_*`: return/read-line side controls, including DET buffer base, crossbar routing, memory power state, vblank/read-line interrupt masks/status/clear bits, and read-line counters.
- `CURSOR0_2_*` / `CURSOR0_3_*`: cursor fetch/control registers for cursor instances tied to HUBP 2 and 3, including enable/mode/pitch/TMZ, surface address, size, position, hot spot, stereo offsets, memory power, and DMDATA control/status.
- `DC_PERFMON9_*` / `DC_PERFMON10_*`: display perf monitor counter control, counter state, run/stop selection, interrupt status/ack fields, and low/high counter value fields.
- `CNVC_CFG0_*` and `CNVC_CUR0_*`: DPP0 converter configuration, pixel format, alpha, format crossbar, FP bias/scale, color keying, pre-dealpha/realpha, pre-CSC matrices including banked variants, degamma, and cursor color controls.
- `DSCL0_*`: DPP0 scaler configuration, coefficient RAM tap select/data, scaling modes, tap counts, manual replicate, scale ratios/init phases for luma/chroma, overscan, OTG blanking, recout/MPC sizing, line-buffer config, memory power, and output buffer controls.
- `CM0_*`: DPP0 color management controls, post-CSC and gamut-remap matrices, bias, gamma correction LUT controls, and large RAMA/RAMB piecewise-linear region programming.

Dependencies are entirely preprocessor-level: consumers need matching register address definitions and helper macros/functions elsewhere that combine these `__SHIFT` and `_MASK` constants with register reads/writes. This file itself defines no functions, types, includes, or runtime logic in the visible chunk.

Integration role: these constants are ABI-relevant hardware programming data for the AMDGPU display driver. They let C code manipulate specific bitfields without embedding raw numeric masks throughout implementation files. The repeated instance suffixes (`2`, `3`, `9`, `10`, `0`) map similar hardware blocks across display pipes/perfmon instances.

Risks:

- Manual edits are high risk: a wrong mask or shift can silently program the wrong hardware bit.
- Several fields have similar names across instances; copy/paste mistakes between `HUBPREQ2` and `HUBPREQ3` or cursor/perfmon instances would be hard to catch by compilation alone.
- Some names appear hardware-source generated and include typos such as `RAED` in `SURFACE_INUSE_RAED_NO_LATCH`; consumers must match the defined symbol exactly.
- The chunk starts mid-definition and ends mid-`CM0_CM_GAMCOR_RAMB_END_CNTL2_G` definition, so this is not a complete view of the header.

Study notes: read this as a register map, not algorithmic code. Group macros by address block comments, then by register name. For each register, `FIELD__SHIFT` gives the bit offset and `FIELD_MASK` gives the writable/readable field mask in the 32-bit register. Paired `_C` fields usually represent chroma/secondary-plane variants, while `_HIGH` fields commonly hold upper address bits or VMID bits.
