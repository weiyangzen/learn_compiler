# Chunk Research: chunk_518ad641a31b_0002

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_0_offset.h`, lines 2490-4985.

## Scope

This chunk is a generated AMD GPU GC 11.0.0 register-offset header fragment. It contains only preprocessor constants: one `reg*` offset macro for each register and a matching `reg*_BASE_IDX` macro identifying the register aperture/base index. There are no functions, structs, enums, or executable statements.

The range starts in the middle of `gc_gceadec`, then covers complete address blocks for GCEA, SPI, RMI, PMM, UTCL1, GCVM/GCVML2, shader, command processor, TCP, and GDS decode regions. It ends in the early part of `gc_gusdec`.

## APIs and Entry Points

The public API in this chunk is the set of generated macros:

- `regNAME` gives a register offset value, for example `regGCVM_L2_CNTL 0x15bc`, `regSPI_SHADER_PGM_RSRC4_PS 0x19a1`, `regCP_HQD_DEQUEUE_STATUS 0x1fe8`, and `regGDS_MEMORY_CLEAN 0x211f`.
- `regNAME_BASE_IDX` gives the base-index selector used by AMDGPU register access helpers. Most blocks in this range use base index `0`; hypervisor/large-aperture blocks such as `gc_rmi_rmidec` and `gc_gusdec` use base index `1`.
- Address-block comments provide the hardware decode grouping and base address, such as `gc_gcvml2vcdec` at `0xa3a0`, `gc_shdec` at `0xb000`, `gc_cppdec` at `0xc080`, and `gc_gdspdec` at `0xcc00`.

Consumers include this header and pass these macros into AMDGPU/MMIO helper layers together with companion `*_sh_mask.h` bitfield definitions. This file does not expose field masks, access permissions, reset values, or programming sequences.

## Register Blocks Covered

- Lines 2490-2539 finish the previous `gc_gceadec` block with 24 GCEA arbitration/priority/SDP reserve offsets from `regGCEA_IO_GROUP_BURST` through `regGCEA_SDP_VCC_RESERVE1`.
- Lines 2540-2579 define `gc_gceadec2` at base `0x9c00`: GCEA misc, latency sampling, MAM, EDC, DSM, GL2C crossbar credit/burst, probe, error-status, and misc2 registers.
- Lines 2580-2589 define `gc_gceadec3` at base `0x9dc0`: GCEA RRET memory reserve, EDC count 3, and SDP enable.
- Lines 2590-2597 define `gc_spipdec2` at base `0x9c80`: `SPI_PQEV_CTRL` and `SPI_EXP_THROTTLE_CTRL`.
- Lines 2598-2659 define `gc_rmi_rmidec` at base `0x2e200`: RMI general control/status, subblock status, crossbar, UTC/UTCL1, formatter, scoreboard, clock, spare, and `CC_RMI_REDUNDANCY` registers.
- Lines 2660-2671 define `gc_pmmdec` at base `0x9f80`: GCR PIO and PMM control/status registers.
- Lines 2672-2681 define `gc_utcl1dec` at base `0x9fb0`: UTCL1 control, ALOG, and status.
- Lines 2682-3635 define the GC virtual-memory and L2-TLB related PF/VC/performance/HV/PSP blocks. These include GCMC aperture and FB location registers, GCVM context control and page-table registers, L2 cache/TLB control, fault status/address/client ID, walker controls, perf counters, per-VMID/PFVF cache fragment sizes, hypervisor VF FB size offsets, and PSP translation-bypass/fault-control windows.
- Lines 3636-4083 define `gc_shdec` at base `0xb000`: shader/SPI program resource, barycentric, LDS, scratch, user-data, debug, trap, wave-save, CU enable, performance, and reserved shader registers.
- Lines 4084-4553 define `gc_cppdec` at base `0xc080`: command processor/CPC/CPG/CPF offsets for CU masks, GDS/VMID state, MEC/ME/queue status, interrupts, preemption, traps, performance counters, queue thresholds, DMA, HQD-related status, and graphics control.
- Lines 4554-4591 define `gc_spipdec` at base `0xc700`: SPI arbitration, GPR management, barrier, WCL, debug, probe mux, and compute wavefront context-save controls.
- Lines 4592-4733 define `gc_cpphqddec` at base `0xc800`: CP HQD/queue descriptor offsets for UTCL1, persistent state, IB control, dequeue/request/status, queue doorbells, EOP/RPTR/WPTR, VMID, PQ/RB bases, atomic/preemption, context-save, and debug/status registers.
- Lines 4734-4761 define `gc_tcpdec` at base `0xca80`: TCP watchpoint address/mask/control registers for watchpoints 0-3.
- Lines 4762-4937 define `gc_gdspdec` at base `0xcc00`: GDS per-VMID base/size, GWS per-VMID allocation, OA per-VMID allocation, GWS/OA reset, compute max wave ID, context-switch status/counters, and memory-clean registers.
- Lines 4938-4985 start `gc_gusdec` at base `0x33000`: GUS IO read/write combine flush, age rate/coefficient, queuing, fixed priority, urgency coefficient/mode, and the beginning of quantized priority controls through `regGUS_IO_RD_PRI_QUANT1_PRI1`.

## Control Flow

There is no runtime control flow. Ordering is the generated hardware register order within each address block. The sequence matters only as documentation of the hardware decode layout and for generated-name consistency; the C preprocessor does not impose initialization or access order.

Driver control flow that uses these offsets is external. Typical external users will select a register by macro name, combine the offset with `BASE_IDX`, and call register read/write helpers. Hardware-visible effects such as queue updates, VM fault handling, GDS reset, or shader trap configuration occur only when those external call sites perform MMIO operations.

## State

The chunk describes hardware state addressability rather than owning software state:

- GCEA/GUS state covers IO client grouping, read/write priority aging, fixed priority, urgency, quantization, SDP credits/reserves, and arbitration knobs.
- RMI/UTCL1/GCUTC/GCUTCL2 state covers request routing, demuxing, xbar and scoreboard control, L1/L2 translation-cache controls, fault-status reporting, and translation-bypass/fault-control registers.
- GCMC/GCVM/GCVML2 state covers GPU memory aperture and frame-buffer mapping, virtual-address context controls for contexts 0-15, page-table base/end/start address registers, VMID/PFVF PTE-cache fragment size controls, L2 cache/TLB policy, walker credit/safety controls, and VM fault address/status/client metadata.
- SH/SPI state covers shader program resource registers, user data mappings, LDS and scratch controls, trap/debug state, CU enable/masking, wave/context-save controls, and SPI arbitration/probe/debug controls.
- CP/CPC/CPG/CPF/HQD state covers command processor queues, doorbells, IBs, MQD/HQD state, dequeue and EOP pointers, VMID assignment, preemption, interrupts, trap/debug, DMA, performance counters, and queue scheduling/status controls.
- TCP state covers four watchpoint slots.
- GDS state covers per-VMID GDS base/size, GWS and OA allocations, reset masks/actions, context-switch counters, and memory-clean signaling.

## Dependencies

This fragment depends on the AMDGPU generated-register ecosystem:

- Companion mask/shift headers, especially `gc_11_0_0_sh_mask.h`, are needed to address fields inside these registers.
- Register access helpers elsewhere in the driver are needed to interpret `BASE_IDX`, select the correct MMIO aperture, and preserve reserved bits during writes.
- Hardware programming order is external. This header gives offsets only; it does not state which registers are read-only, write-one-to-clear, volatile, privileged, PF-only, VF-visible, or context-switched.
- The naming contract is generated and stable by convention: `reg` prefix for offsets, `_BASE_IDX` suffix for aperture selection, and address-block comments for decode regions.
- Several blocks correspond to virtualization/security surfaces (`PF`, `VC`, `HV`, `PSP`, `PFVF` naming in macros). Correct use depends on driver code that knows the active function level and firmware-mediated access policy.

## Risks and Edge Cases

- The range starts mid-block. The address-block comment for the initial GCEA macros is outside this chunk at line 2426, so this report infers those first 24 macros are the tail of `gc_gceadec`.
- The range ends mid-block. `gc_gusdec` continues after line 4985, so the GUS priority/quantization register set is incomplete here.
- Offset values are not full physical addresses by themselves. They must be interpreted with the generated base index and the driver MMIO base tables. Treating `0x15bc` or `0x20a0` as absolute addresses would be wrong.
- Many blocks expose registers with likely side effects: VM fault status/control, queue dequeue/request/status, doorbells, preemption, GDS reset/memory clean, TCP watchpoints, shader trap/debug, and priority arbitration registers. This header does not encode safe access ordering or read/modify/write requirements.
- Repeated per-context and per-VMID register runs are easy to mishandle with hand-written loops. The header includes explicit context 0-15 and VMID 0-15 names, but some neighboring groups have sparse gaps or nonuniform suffixes.
- Virtualization-sensitive registers in PF/HV/PSP/PFVF-adjacent ranges may not be legal from every execution context even though the macros are globally visible to C code.
- Generated macro drift is hard to catch by local inspection because this file has thousands of near-identical defines. Any manual change to one offset or base index can silently misprogram hardware.

## Unresolved Cross-Chunk References

- Previous lines contain the start of `gc_gceadec`, including the address-block comment and earlier GCEA IO client-map/combine-flush offsets immediately before line 2490.
- Later lines continue `gc_gusdec` after `regGUS_IO_RD_PRI_QUANT1_PRI1`, including the rest of the GUS priority quantization and subsequent register groups.
- Field-level semantics for every offset in this chunk are unresolved without the companion mask/shift header.
- Actual call sites that read/write these registers are outside this chunk, so access permissions, lock/context requirements, interrupt interactions, firmware dependencies, and reset sequencing remain cross-file concerns.
- The per-file merged report should reconcile this chunk with surrounding chunks to avoid treating the initial GCEA tail or final GUS start as complete address blocks.
