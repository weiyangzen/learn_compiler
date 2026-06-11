## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/tpc3_qm_regs.h`
Auto-generated MMIO register map for the `TPC3_QM` queue manager block (`Prototype: QMAN`); it exposes global config/error/status registers, producer queue (`PQ_*`), completion queue (`CQ_*`), command processor message/LDMA/fence registers, and debug buffer reads. Dependencies are only C preprocessor inclusion plus whatever driver code performs MMIO on these offsets; integration-wise this is the address authority for TPC3 queue submission/completion plumbing. Risks/study notes: no bitfields or types are documented here, so semantic meaning must come from call sites or specs; register naming symmetry with other `TPCx_QM` headers suggests generated per-instance offsets.

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/tpc3_rtr_regs.h`
Auto-generated register definitions for `TPC3_RTR` (`Prototype: TPC_RTR`), covering arbitration knobs for HBW/LBW read/write paths, debug arbiters, split/rate-control registers, address-range masks/bases, regulator result registers, and scrambler controls. It integrates as the routing/interconnect tuning surface for TPC3 traffic rather than execution state. Risks/study notes: this file is pure offsets, so ordering and naming are the only ABI; visible typo `WPLIT_WR_TST_TOLEN` indicates consumers must trust exact generated names, not normalized spelling.

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/tpc4_cfg_regs.h`
Large auto-generated config-space map for `TPC4_CFG` (`Prototype: TPC`), defining kernel descriptor layout: eight `KERNEL_TENSOR_n` descriptors with per-dimension size/stride/base-offset, kernel base/TID/SRF registers, execution/status/control registers, QM shadow tensor/kernel descriptors, AXI user fields, and MBIST controls. This header is central to programming a TPC workload descriptor and mirrors both execution-side (`KERNEL_*`) and queue-manager-side (`QM_*`) views. Risks/study notes: descriptor ABI is implicit in register ordering; typos like `ICACHE_BASE_ADDERESS` show names are generated artifacts and should not be “fixed” in code.

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/tpc4_cmdq_regs.h`
Register map for `TPC4_CMDQ` (`Prototype: CMDQ`), focused on command queue global control, completion queue management, CP message bases, LDMA offsets, fences, status, and CQ buffer inspection. It depends on external MMIO helpers and likely pairs with async-event handling for command queue faults/completions. Risks/study notes: unlike `QM`, there is no producer queue block here; the split between CMDQ and QM headers is important for understanding which engine owns submission versus completion state.

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/tpc4_qm_regs.h`
Auto-generated queue-manager offsets for `TPC4_QM`, structurally matching `TPC3_QM`: global config/status, producer/completion queue registers, CP/LDMA/fence state, and PQ/CQ debug buffers. Integration role is per-TPC submission/completion control for TPC4, with the file serving as a hardware ABI fragment consumed by low-level driver logic. Risks/study notes: per-instance files differ mainly by base address, so accidental cross-include would silently target the wrong hardware block.

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/tpc4_rtr_regs.h`
Offset table for `TPC4_RTR`, again exposing HBW/LBW arbitration, debug, split, range-hit/mask/base, regulator, and scrambling registers. The file’s purpose is interconnect/router configuration for TPC4 rather than compute or queue configuration. Risks/study notes: repeated structure across TPC routers suggests tooling-generated consistency, but there are no compile-time guards against mixing router families or misusing mask/base pairs.

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/tpc5_cfg_regs.h`
`TPC5_CFG` is the TPC5 analogue of the TPC4 config header: kernel tensor descriptors, TID geometry, SRF payloads, execution controls/status, QM-side mirror descriptors, user attributes, and MBIST registers. It integrates as the register-level schema for constructing and launching TPC5 kernels. Risks/study notes: the file is effectively a packed hardware descriptor definition encoded as macros; understanding dimensional semantics requires external users, since only naming conveys structure.

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/tpc5_cmdq_regs.h`
Auto-generated `TPC5_CMDQ` register offsets for global command-queue state, CQ programming/status, CP message bases, LDMA commit parameters, fence counters/data, and debug buffer reads. This is part of the per-engine queue execution path and likely works with `goya_async_events.h` IDs for TPC5 CMDQ/QM events. Risks/study notes: the header is minimal but ABI-sensitive; all semantics are in naming and address layout.

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/tpc5_qm_regs.h`
Per-instance queue manager map for `TPC5_QM`, including PQ/CQ configuration, push/status/rate-limiting, CP message and fence plumbing, and buffer debug accessors. Its integration role is identical to other `TPCx_QM` headers but with TPC5-specific base addresses. Risks/study notes: because PQ and CQ fields are nearly identical across blocks, code review should watch for copy/paste use of the wrong header constant set.

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/tpc5_rtr_regs.h`
`TPC5_RTR` defines the router/interconnect control surface for TPC5: arbitration knobs, debug counters, split coefficients/timeouts, address-range filters, regulator, and scrambling. Dependencies are limited to inclusion in driver code that knows register field encodings. Risks/study notes: spelling anomalies persist (`WPLIT_*`), reinforcing that generated symbol names are stable ABI identifiers even if cosmetically wrong.

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/tpc6_cfg_regs.h`
`TPC6_CFG` is another generated TPC programming map with the same major regions: kernel tensor descriptors, kernel base/TID/SRF/config, execution/status registers, QM mirror descriptors, AXI user fields, and MBIST controls. Integration-wise it is the MMIO schema for programming TPC6 work and observing engine state. Risks/study notes: because there are many contiguous descriptor registers, off-by-one addressing bugs would be easy if code ever computes offsets instead of using these macros.

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/tpc6_cmdq_regs.h`
`TPC6_CMDQ` supplies command-queue register offsets for TPC6, centered on global command-queue control, CQ configuration/state, CP message and LDMA offsets, fence/status registers, and CQ buffer peek support. It fits between higher-level scheduling logic and raw MMIO operations. Risks/study notes: this header has no producer-queue definitions, so it should be paired with the corresponding QM header when studying full submission flow.

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/tpc6_qm_regs.h`
Queue-manager offset map for `TPC6_QM`; symbols cover global config/error reporting, producer/completion queues, CP and fence machinery, and debug buffers. It integrates as the per-engine queue-management address space for TPC6. Risks/study notes: the file is structurally identical to other TPC QM headers except for base addresses, so diffs across instances are mainly useful for spotting address windows, not behavior changes.

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/tpc6_rtr_regs.h`
Auto-generated `TPC6_RTR` register list for traffic arbitration and routing around TPC6, including HBW/LBW arbiters, split control, range filters, regulator outputs, and scrambling support. It is part of the memory/interconnect path rather than kernel descriptor programming. Risks/study notes: there are many mask/base register banks with numbered suffixes; consumer code must preserve pairing and index discipline.

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/tpc7_cfg_regs.h`
`TPC7_CFG` provides the TPC7 kernel/config descriptor map: eight kernel tensor descriptor blocks, kernel/TID/SRF/config registers, execution/status controls, QM mirror descriptors, AR/AW user configuration, and MBIST controls. It integrates as the final TPC instance’s main programming surface and visibly matches TPC4–TPC6 structure. Risks/study notes: the mirrored `KERNEL_*` and `QM_*` regions imply two descriptor views; that distinction is likely important when tracing submission versus execution-state ownership.

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/tpc7_cmdq_regs.h`
Register definitions for `TPC7_CMDQ`, with the now-familiar CMDQ layout: global control, completion queue pointers/status/rate limits, CP message bases, LDMA/fence state, and CQ debug buffer. It is the command-queue MMIO interface for TPC7. Risks/study notes: only CQ-related queue state is present here, so queue submission studies need this file plus `tpc7_qm_regs.h`.

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/tpc7_nrtr_regs.h`
This file differs from the earlier router headers: it maps `TPC7_NRTR` (`Prototype: IF_NRTR`), exposing max-credit registers, debug arbiters, split control, range filter banks, regulator results, and scrambling, but no separate HBW/LBW read/write arbitration matrices. Integration role appears to be a lighter “interface NRTR” variant for TPC7. Risks/study notes: consumers cannot assume all router headers are shape-compatible; `NRTR` and `RTR` blocks expose overlapping but not identical register families.

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/tpc7_qm_regs.h`
`TPC7_QM` is the queue-manager register map for TPC7, defining global state, producer/completion queues, CP message/LDMA/fence registers, and debug buffers. It integrates with TPC7 command submission and completion handling and likely aligns with `GOYA_ASYNC_EVENT_ID_TPC7_QM`. Risks/study notes: as with other QM headers, there is no semantic documentation of individual bitfields; names and address grouping are the only visible guides.

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/tpc_pll_regs.h`
Auto-generated PLL register map for the shared `TPC_PLL` block, covering divider parameters (`NR/NF/OD/NB`), config/reset/lock handling, divider programming and busy flags, clock gating/relaxation, and frequency-calculation thresholds. This header integrates outside the per-TPC execution path, in clocking and stability management for TPC-related logic. Risks/study notes: clock-control registers are high impact and underspecified here; field semantics must come from surrounding driver code or hardware docs.

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/goya.h`
Core Goya platform constants: PCI BAR IDs/sizes, CFG/SRAM/HOST address windows, DRAM base, MSI-X entry count, queue entry size, ASID count, protection-bit offset, DMA/TPC/MME counts. This is the architectural configuration header that other driver code will use to size mappings, enumerate engines, and interpret hardware layout. Risks/study notes: values here are ABI-defining for resource management; `TPC_MAX_NUM 8` aligns with the per-instance register headers and async-event enum coverage.

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/goya_async_events.h`
Defines `enum goya_async_event_id`, a dense map from named hardware async events to numeric IDs: PCIe, ECC/parity, SRAM banks, per-TPC decoder/BMON/kernel errors, MMU, DMA, DDR, thermal/power, queue managers, command queues, and control events like reset/halt. Dependencies are pure C enum consumers; integration-wise this is the symbolic bridge between firmware/hardware event packets and driver-side dispatch/logging. Risks/study notes: the IDs are sparse and hardware-facing, so numeric stability matters; the terminal `GOYA_ASYNC_EVENT_ID_SIZE` is enum-count-based, not explicitly tied to `LAST_VALID_ID`.
