## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_2_0_sh_mask.h`

Partial view of a large AMDGPU DCN 4.2.0 ASIC register bitfield header. This chunk is entirely preprocessor constants: `*_SHIFT` bit positions and `*_MASK` values for hardware registers. It contains no functions, types, control flow, includes, or direct register I/O; consumers are other AMD display driver code that composes, masks, shifts, reads, or writes MMIO register fields.

Important visible register groups:

- `DCHUBBUB_*`: display hub buffer control/status fields for memory power, CRC capture, DCC statistics, compbuf/DET sizing, arbitration, QoS, DRAM/self-refresh/P-state policy, MALL status, timers, timeout detection, soft reset, clock gating, and debug/performance measurement.
- `DC_PERFMON5_*` and `DC_PERFMON6_*`: perf monitor counter control/state/value fields, including event selection, counter modes, interrupt status/ack, read selection, and high/low counter values.
- `DCN_VM_CONTEXT0..15_*`: VM context page table depth/block size, page table base/start/end addresses, plus default address and VM fault control/status/address fields.
- `HUBP0_*` and `HUBP1_*`: hub pipe surface configuration, tiling, viewport, request sizing, blank/reset/status, clock gating, VMPG, MALL, debug muxes, and status. `HUBP1` begins near the end and is cut off.
- `HUBPREQ0_*`: request-side surface pitch/address/meta-address/control/flip/interrupt/in-use state, TTU/QoS timing, VM aperture/TLB settings, prefetch/vblank/flip/nominal timing parameters, cursor timing, memory power, and status.
- `HUBPRET0_*`: return-path read-line, interrupt, memory power, and pixel routing/crossbar fields.
- `CURSOR0_0_*`: cursor surface address, size, position, hot spot, stereo, DMDATA, memory power, and HUBP 3DLUT fields.

Dependencies are implicit: these macros only become meaningful alongside matching register address definitions and AMD DC register access helpers elsewhere. The naming convention encodes register and field names, allowing generic macros to set or get fields using the paired `SHIFT` and `MASK`.

Integration role: this file is ABI/binary-tooling relevant because it captures the hardware register layout for DCN 4.2.0. Driver behavior depends on these constants matching silicon documentation exactly. Incorrect masks or shifts would cause writes to wrong bits, affecting display memory power management, VM fault handling, surface flips, clock gating, MALL usage, cursor operation, and performance counters.

Risks and sharp edges:

- This chunk starts mid-definition and ends mid-`HUBP1` definition, so the visible content is incomplete.
- Many fields are status/clear/enable bits packed in one register; code using them must preserve unrelated bits during read-modify-write.
- Several fields use full-width masks like `0xFFFFFFFFL`; callers must handle value width and signedness carefully.
- Repeated per-context/per-pipe definitions invite copy/paste mistakes; visible `HUBP0` and `HUBP1` fields are mostly parallel.
- Some names expose likely hardware typo/stability issues, e.g. `DISABL_EXIT...` and `RAED_NO_LATCH`; these should not be “fixed” casually because consumers may depend on exact macro names.

Study notes: read this as generated register metadata, not handwritten logic. The useful unit is each register comment plus its field macros. To understand behavior, pair these masks with the corresponding address header and the driver code that programs DCN hubbub, hubp, VM, cursor, and perfmon blocks.
