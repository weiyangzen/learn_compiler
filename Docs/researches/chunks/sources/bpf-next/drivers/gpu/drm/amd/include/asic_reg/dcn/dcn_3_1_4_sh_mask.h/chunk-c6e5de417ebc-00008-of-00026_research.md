## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_4_sh_mask.h`

Partial view of an AMDGPU DCN 3.1.4 register bitfield mask/shift header. This chunk is entirely C preprocessor definitions for hardware register fields: each register field has a `__SHIFT` and matching `_MASK`, used by driver code to pack, extract, or update MMIO register values without hard-coding bit positions.

Important visible register groups include:

- `DCN_VM_CONTEXT10` through `DCN_VM_CONTEXT15`: VM page-table control and base/start/end logical page number fields. These define page table depth/block size and 32-bit high/low page directory or logical page ranges.
- `DCN_VM_DEFAULT_ADDR_*` and `DCN_VM_FAULT_*`: default VM address, fault control, fault status, and fault address fields. These are relevant to display VM fault handling and interrupt/status clearing.
- `HUBP0`, `HUBP1`, `HUBP2`: display hub pipe surface configuration, tiling, viewport, request sizing, clock gating, blank/reset/status, timeout, underflow, and measurement-window controls.
- `HUBPREQ0`, `HUBPREQ1`, `HUBPREQ2`: surface pitch/address/meta-address, VMID, DCC/TMZ surface controls, flip controls/interrupts, in-use address tracking, TTU/QoS timing, VM aperture/TLB controls, prefetch/vblank/flip/nominal delivery parameters, cursor timing, and request memory power controls.
- `HUBPRET0`, `HUBPRET1`: return-path/control fields for DET buffer base, channel crossbar source selection, memory power state, read-line windows, vblank/read-line interrupts, and read-line status.
- `CURSOR0_0`, `CURSOR0_1`: cursor enable/mode/pitch/TMZ/address/size/position/hotspot/stereo/DMDATA/QoS/status fields.
- `DC_PERFMON6`, `DC_PERFMON7`: performance counter control/state/value/interrupt fields for HUBP-related DC perf monitors.

Dependencies are implicit rather than expressed in this chunk: these macros are intended to be consumed by AMD display driver register access helpers that combine symbolic register addresses from companion headers with these mask/shift definitions. No functions, structs, includes, or build rules are visible here.

Integration role: this header is ABI/binary-tooling relevant because the constants encode the hardware programming contract. A wrong shift or mask can silently program the wrong register bits, causing display corruption, VM faults, missed interrupts, power-management failures, or invalid performance counter readings. The repeated `HUBP<n>`/`HUBPREQ<n>`/`HUBPRET<n>`/`CURSOR0_<n>` pattern suggests per-pipe generated definitions with identical field layouts across instances.

Risks and caveats:

- The chunk starts mid-definition (`FFFFFFFFL`) and ends mid-line at `HUBPREQ2_DCN_DMDATA_VM_CNTL__DMDATA_VM_FAULT_STATUS_CLEAR_MASK`, so file guards, provenance, earlier macros, and later definitions are unavailable.
- These are raw numeric constants; validation depends on the external register spec/generator, not on type checking.
- Many masks use signed-looking `L` literals such as `0x80000000L`; consumers should use unsigned-compatible register types to avoid sign-extension surprises in expressions.
- Status/clear fields are adjacent in several registers, so read-modify-write code must avoid accidentally clearing latched status bits.
- Several fields encode addresses split into low/high registers with only 16-bit or 4-bit high masks; address packing must match hardware granularity and not assume full 64-bit high fields.

Study notes: read this file alongside the corresponding `*_offset.h` or register address header and the DCN HUBP/HUBPREQ implementation that writes these fields. The most useful pattern is `FIELD = (value << SHIFT) & MASK`; for extraction, `(reg & MASK) >> SHIFT`. Focus especially on flip control, VM/TLB setup, DCC/TMZ surface control, and underflow/fault status paths, since those fields affect visible display behavior and error handling.
