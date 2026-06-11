## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_1_offset.h`

Partial chunk of an AMD DCN 3.5.1 ASIC register-offset header. It defines preprocessor constants mapping symbolic display-engine register names to MMIO-style offsets, plus matching `*_BASE_IDX` constants. All visible `*_BASE_IDX` values are `2`.

Purpose: provide compile-time register address symbols for AMDGPU display code. The visible region covers DCHUBBUB arbitration, VM context registers, HUBP/HUBPREQ/HUBPRET/cursor blocks for pipes 0-3, DPP/CNVC/DSCL/CM blocks for DPP 0-2, and DC perfmon blocks.

Important symbol groups:
- `regDCHUBBUB_ARB_*`: arbitration, QoS, DRAM state, watermark sets A-D, p-state change watermarks, MALL, timeout, global timer, surface checks, VTG controls, soft reset, clock/control/status/debug.
- `regDCN_VM_CONTEXT0_*` through `regDCN_VM_CONTEXT15_*`: VM context controls and page-table base/start/end address registers, followed by default address and VM fault registers.
- `regHUBP{0..3}_*`: surface config, viewport, request sizing, clock, MALL, debug, measurement, status.
- `regHUBPREQ{0..3}_*`: surface pitch/address/meta-address, flip/in-use tracking, TTU/QoS timing, VM aperture/TLB, blanking/destination/prefetch/vblank/flip/nominal delivery parameters, cursor settings, memory power and status registers.
- `regHUBPRET{0..3}_*`: return/read-line control, interrupt, value, and status registers.
- `regCURSOR0_{0..3}_*`: cursor control, surface address, size, position, hotspot, stereo, memory power, DMDATA control/status/software data.
- `regDPP_TOP{0..2}_*`, `regCNVC_CFG{0..2}_*`, `regCNVC_CUR{0..1}_*`, `regDSCL{0..1}_*`, `regCM{0..1}_*`: display pipe processing, color conversion, cursor conversion, scaler, and color-management registers.
- `regDC_PERFMON6` through `regDC_PERFMON12`: perf counter/perfmon control, state, current value, high/low counter registers.

Dependencies are purely preprocessor-level: this file supplies macros and does not include code, types, functions, or runtime logic in the visible chunk. Consumers must pair these offset macros with matching mask/shift headers and register access helpers elsewhere.

Integration role: this is ABI/binary-tooling-relevant hardware description data. The numeric constants are the contract between driver code and the DCN 3.5.1 hardware register map. The repeated pipe-indexed naming pattern lets shared display code select per-instance registers by macro naming or generated register tables.

Risks:
- Any wrong offset silently targets the wrong hardware register.
- The chunk starts mid-definition, so file-level guards/includes and earlier register ranges are not visible.
- Repeated blocks are highly regular but not identical in absolute offsets; copy/paste or generator errors would be hard to spot manually.
- The `BASE_IDX` value is uniform here, but consumers may rely on that bank index when calculating register addresses.

Study notes:
- Treat this header as generated or table-like source, not hand-written logic.
- Compare pipe instances by block: HUBP0 starts at `0x05e5`, HUBP1 at `0x06c1`, HUBP2 at `0x079d`, HUBP3 at `0x0879`; each instance repeats the same register families.
- DPP blocks similarly repeat with shifted offsets: DPP0 begins around `0x0cc5`, DPP1 around `0x0e30`, DPP2 around `0x0f9b`.
- When debugging register access, verify both the symbolic macro and its paired `*_BASE_IDX`.
