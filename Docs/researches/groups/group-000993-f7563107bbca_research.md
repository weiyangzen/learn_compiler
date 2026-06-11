## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/nic1_qm0_regs.h`
Purpose: auto-generated MMIO register map for Gaudi `NIC1_QM0` (`QMAN` block). It exports only `#define` constants and an include guard; there are no structs, enums, helpers, or bitfields.

Important symbols/configuration: register groups are laid out by function: `GLBL_*` for global config/status/protection/error capture, `PQ_*` for four producer queues (`_0.._3` base/size/PI/CI/config/status), `CQ_*` for five completion queues (`_0.._4` config/pointers/control/status/IFIFO count), `CP_*` for command-processor messaging, LDMA offsets, fences, barriers, debug, and current instruction state, then `ARB_*` for arbitration/credits/weights/error state, followed by `CGM_*`, `LOCAL_RANGE_*`, rate-limit config, `GLBL_AXCACHE`, indirect APB gateway registers, and final global error/mem-init registers. Base address is `0xD20000`; queue-manager-local layout extends through `mmNIC1_QM0_GLBL_MEM_INIT_BUSY` at `0xD20D00`.

Dependencies/integration role: this header depends only on the C preprocessor and is meant to be consumed by driver code that performs raw MMIO reads/writes. It is effectively ABI-like hardware metadata: other code must supply accessors and separate bit masks/field encodings.

Risks/study notes: because it is auto-generated and flat, correctness depends entirely on selecting the right instance header; using `QM0` vs another QM silently shifts all accesses. Names such as `ARB_CHOISE_*` preserve hardware-generation spelling, so grep patterns should match the typo. There are no field definitions here, so meaningful study requires pairing these offsets with code that programs queue sizes, producer/consumer indices, fence counts, and arbitration credits.

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/nic1_qm1_regs.h`
Purpose: same register-schema header as `nic1_qm0_regs.h`, but for Gaudi `NIC1_QM1`. It is another auto-generated constant table for one QMAN instance.

Important symbols/configuration: macro families are identical to `NIC1_QM0`: `GLBL_*`, `PQ_*`, `CQ_*`, `CP_*`, `ARB_*`, `CGM_*`, local-range/rate-limit/cache/indirect-APB/error registers. The visible distinction is the address window: global block starts at `0xD22000`, arbitration at `0xD22A00`, and mem-init busy at `0xD22D00`. The queue counts remain four PQs, five CQs/CP contexts, and thirty-two arbitration credit/status entries.

Dependencies/integration role: same consumption model as the other generated register headers. Driver logic can reuse the same programming sequence as `QM0` if it swaps in this header’s offsets.

Risks/study notes: this file is structurally isomorphic to `NIC1_QM0`; the main review task is validating base-address translation, not semantics. Because no symbolic relationship is encoded between `QM0` and `QM1`, duplicated driver code can easily select the wrong macro namespace. Treat it as instance-specific address data, not reusable logic.

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/nic2_qm0_regs.h`
Purpose: auto-generated register-offset header for Gaudi `NIC2_QM0` QMAN. Like the other files, it is a pure hardware-address manifest.

Important symbols/configuration: identical register families and indexing scheme to the `NIC1` headers, but relocated to the `NIC2_QM0` base window starting at `0xD60000`. Notable anchor ranges are `GLBL_*` near `0xD60000`, `CQ_*` around `0xD60110+`, `CP_*` around `0xD60228+`, `ARB_*` from `0xD60A00`, and final diagnostics/error/mem-init registers ending at `0xD60D00`.

Dependencies/integration role: intended for low-level accelerator/NIC driver code that configures queues, completion handling, command processing, and arbitration for this specific queue-manager instance. No other dependencies are visible in-file.

Risks/study notes: because the layout matches other instances exactly, bugs are likely to be copy/paste instance-selection errors rather than semantic misunderstandings. This header alone does not reveal bit meanings or reset values, so it is useful mainly for mapping driver access sites to hardware sub-blocks.

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/nic2_qm1_regs.h`
Purpose: register-address definition header for `NIC2_QM1`, auto-generated from hardware data and marked non-editable.

Important symbols/configuration: same macro taxonomy as every QMAN instance: global config/protection/status, four producer queues, five completion queues, five CP contexts with message bases/fences/barriers/debug, thirty-two arbitration credit entries, then CGM/local-range/rate-limit/cache/APB/error support. The address base is `0xD62000`, preserving the same relative offsets as `NIC2_QM0`.

Dependencies/integration role: serves as instance-specific address plumbing for MMIO code. Any shared QMAN programming logic can target `NIC2_QM1` by binding to this macro set.

Risks/study notes: the lack of abstractions means the header is stable as data but brittle in use; mixing `NIC2_QM0` and `NIC2_QM1` macros would still compile. The repeated pattern suggests the real semantic study target is the common QMAN programming model, while this file is just one address instantiation of it.

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/nic3_qm0_regs.h`
Purpose: auto-generated MMIO register map for the `NIC3_QM0` QMAN hardware block.

Important symbols/configuration: same visible structure as earlier files, now rooted at `0xDA0000`. The header exposes control/status for global behavior (`GLBL_CFG*`, `GLBL_PROT`, `GLBL_ERR_*`), queue state (`PQ_*`, `CQ_*`), command processor messaging and synchronization (`CP_MSG_BASE*`, `CP_FENCE*`, `CP_BARRIER_CFG_*`, `CP_CURRENT_INST_*`), arbitration (`ARB_WRR_WEIGHT_*`, `ARB_MST_AVAIL_CRED_*`, `ARB_ERR_*`), and system-level side registers (`CGM_*`, `LOCAL_RANGE_*`, bandwidth limiters, `IND_GW_APB_*`).

Dependencies/integration role: this header is likely included where Gaudi NIC3 queue-manager registers are programmed or polled. It contributes hardware offsets only; actual semantics depend on surrounding driver code.

Risks/study notes: macro names encode some operational hints, but there are no field masks, so a reader cannot infer exact programming values from this file alone. The consistent block layout across NICs makes diffing base addresses useful: `NIC3_QM0` is the same schema translated into the `0xDAxxxx` region.

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/nic3_qm1_regs.h`
Purpose: companion register map for `NIC3_QM1`, again auto-generated and intended as immutable generated source.

Important symbols/configuration: all groups from `NIC3_QM0` reappear unchanged in shape: global registers, four PQ slots, five CQ slots, CP messaging/LDMA/fences/barriers/debug, arbitration state/weights/credits, and final CGM/local-range/rate-limit/APB/error controls. Base window is `0xDA2000`, so this is the `QM1` sibling of the prior `QM0` instance.

Dependencies/integration role: instance-specific address source for shared QMAN/NIC3 driver routines. The inclusion guard `ASIC_REG_NIC3_QM1_REGS_H_` prevents multiple inclusion, but there is no other compile-time machinery.

Risks/study notes: the register list is wide and flat, so mistakes tend to be namespace/address selection errors rather than syntax errors. `CP_*` and `ARB_*` areas dominate the later part of the map, which is a useful study cue if tracing queue execution or arbitration issues in higher-level code.

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/nic4_qm0_regs.h`
Purpose: generated register-offset catalog for Gaudi `NIC4_QM0` QMAN.

Important symbols/configuration: same canonical QMAN layout, with base `0xDE0000`. Key visible subregions are `GLBL_*` for top-level enable/protection/security/status/error capture, `PQ_*` producer queues, `CQ_*` completion queues and pointer/status mirrors, `CP_*` for command-processor state and DMA/message/fence infrastructure, `ARB_*` for weighted round-robin and credit accounting, and the tail-end CGM/range/rate-limit/cache/APB/error registers.

Dependencies/integration role: used by device code that directly touches the `NIC4_QM0` hardware aperture. It is standalone data and does not itself impose any runtime logic.

Risks/study notes: because the file is machine-generated, manual fixes are inappropriate; any discrepancy should be corrected at the generator/source-of-truth level. For study, the most useful observation is that every functional block retains the same relative offsets seen in prior NIC/QM headers, making cross-instance reasoning straightforward.

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/nic4_qm1_regs.h`
Purpose: auto-generated register definitions for `NIC4_QM1`, the second QMAN instance under NIC4.

Important symbols/configuration: macro inventory matches `NIC4_QM0` exactly, including global config, queue descriptors/state, CP message and fence plumbing, arbitration weights/credits/errors, and the closing CGM/local-range/rate-limit/cache/APB/error registers. The entire map is shifted to the `0xDE2000` base region, with arbitration beginning at `0xDE2A00` and `GLBL_MEM_INIT_BUSY` at `0xDE2D00`.

Dependencies/integration role: provides the instance-local address constants that shared queue-manager logic would need when targeting NIC4’s `QM1` window. No visible coupling beyond inclusion in C source.

Risks/study notes: this header is best treated as address metadata, not behavioral documentation. Since all eight files share the same schema, reviewers should focus on base-address correctness, instance naming, and whether calling code cleanly abstracts over the duplicated macro namespaces.
