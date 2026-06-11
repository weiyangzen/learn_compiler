## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_0_sh_mask.h`

Partial generated-style C header defining DCN 3.5.0 AMD display register bitfield `__SHIFT` and `_MASK` macros. This chunk is pure preprocessor data: no functions, types, includes, or control flow are visible. It starts mid-definition and ends truncated inside `CURSOR0_3_DMDATA_CNTL`, so file guards and full register coverage are not visible.

Important symbol families visible:

- `HUBP1`, `HUBP2`, `HUBP3`: hub pipe surface and hub control fields, including surface format, tiling, viewport start/dimensions, request sizing, blank/reset/status bits, clock gating/status, VM page config, and DCFCLK/DPPCLK measurement windows.
- `HUBPREQ1`, `HUBPREQ2`, `HUBPREQ3`: request-side surface programming fields: pitch, VMID, primary/secondary surface and metadata addresses split into low/high registers, TMZ/DCC controls, flip control and flip interrupts, in-use/earliest-in-use addresses, TTU/QoS timing, VM aperture/TLB controls, prefetch/vblank/flip/nominal timing parameters, cursor timing, and request memory power controls/status.
- `HUBPRET1`, `HUBPRET2`, `HUBPRET3`: return-side/display pipe fields: DET buffer base, component crossbar source selection, memory power controls/status, read-line controls, vblank/read-line interrupts, read-line value/status.
- `CURSOR0_1`, `CURSOR0_2`, `CURSOR0_3`: cursor plane controls: enable/mode, magnify, TMZ, pitch, rotation/mirroring bypass, chunking, surface address low/high, size, position, hot spot, stereo offsets, destination offset, cursor memory power, and DMDATA address/control/status/QoS/software data fields.
- `DC_PERFMON7`, `DC_PERFMON8`: display perf monitor counter controls, counter state packing, perfmon control, counter-value interrupt/ack bits, high/low counter value reads.

Dependencies are implicit: consumers must combine these masks/shifts with register read/write helpers elsewhere in the AMD DRM display driver. The visible chunk itself depends only on the C preprocessor and fixed-width register semantics implied by 32-bit hexadecimal masks. The `L` suffix appears throughout mask constants, so callers need compatible integer handling when composing values.

Integration role is hardware-facing: these macros encode MMIO bit layout for DCN 3.5.0 display blocks. They are ABI/binary-tooling relevant because incorrect values change actual register programming for display scanout, memory requests, VM/TLB behavior, interrupt handling, power gating, cursor display, and performance counters.

Risks:

- Any wrong shift or mask can silently program the wrong register bits; many fields control address high bits, VMID, memory power, interrupts, or underflow/status clearing.
- Low/high address macros expose split address programming; high masks are often `0x0000FFFFL`, while VMID fields occupy high bits such as `0xF0000000L`.
- Status and clear bits share registers in several families; write sequences must avoid clearing or acknowledging unrelated status bits.
- Repeated per-instance blocks are highly similar. Copy/paste or generator errors may be hard to detect by inspection because `HUBP1/2/3`, `HUBPREQ1/2/3`, and `CURSOR0_1/2/3` mostly differ only by instance number.
- This is only a middle chunk; completeness, include guards, generation provenance, and nearby offset definitions cannot be verified from the provided text.

Study notes: read these macros as a register schema, not executable logic. The name pattern is `REGISTER__FIELD__SHIFT` plus `REGISTER__FIELD_MASK`; values should be used together as `(value << SHIFT) & MASK`. Grouping by prefix maps naturally to display pipeline stages: `HUBP` config/control, `HUBPREQ` memory request/timing, `HUBPRET` return/read-line/interrupt handling, `CURSOR` overlay cursor programming, and `DC_PERFMON` instrumentation.
