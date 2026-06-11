## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/gaudi2_regs.h`
Purpose: top-level Gaudi2 register-aggregation header for the HabanaLabs driver. It centralizes hundreds of auto-generated block headers plus a smaller hand-written layer of derived offsets and cross-instance stride macros.

Important symbols/configuration: includes block-specific `*_regs.h` and `*_masks.h` files; defines fixed MMIO constants like `mmGIC_DISTRIBUTOR__5_GICD_SETSPI_NSR`; derives reusable strides such as `DCORE_OFFSET`, `PDMA_OFFSET`, `NIC_OFFSET`, `ARC_FARM_OFFSET`; derives per-block field offsets for TPC, MME, DMA/QM, MMU/STLB, RTR/RAZWI, VDEC bridge, and NIC UMR/QM addressing.

Dependencies: entirely depends on included auto-generated register base headers and mask headers. Many derived macros assume naming/spacing consistency across repeated hardware instances, e.g. `mmDCORE1_* - mmDCORE0_*`.

Integration role: this is the practical entry point higher-level Gaudi2 driver code would include when programming multiple engines with shared helper logic. It enables generic code to compute “same register on another instance” via deltas instead of hardcoding every block.

Risks: correctness hinges on generator stability and instance layout symmetry; a renamed or irregular register immediately breaks stride math silently. Mixed hand-written and generated content means manual review is needed after ASIC spec churn. Some macros encode base-relative offsets from one exemplar block, so reuse assumes all sibling blocks are register-compatible.

Study notes: pay attention to the distinction between absolute MMIO addresses (`mm...`) and base-relative offsets (`..._OFFSET`). The RAZWI/RTR and MMU/STLB helpers are especially integration-relevant because they translate raw register maps into reusable fault-handling logic.

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/nic0_qm0_cgm_regs.h`
Purpose: auto-generated register map for NIC0 queue manager clock-gating module (`QMAN_CGM`).

Important symbols/configuration: only three registers are exposed: `CFG`, `STS`, `CFG1`, suggesting simple enable/status/tuning control for QM clock gating.

Dependencies: standalone address definitions; likely paired with higher-level QM logic in `nic0_qm0_regs.h`.

Integration role: lets the driver manage or inspect queue-manager clock-gating around NIC submission/completion activity.

Risks: no masks are present here, so callers must know field layouts elsewhere or treat whole-register values opaquely.

Study notes: useful mostly as a satellite block; most functional QM programming is in `nic0_qm0_regs.h`.

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/nic0_qm0_regs.h`
Purpose: full auto-generated MMIO map for NIC0 queue manager (`QMAN`), covering producer queues, completion queues, command processor, arbitration, and status.

Important symbols/configuration: major groups are `GLBL_*` global control/error registers; `PQ_*` producer queue base/size/index/config; `CQ_*` completion queue config/status/pointers; `CP_*` command-processor message/fence/status/predicate/debug registers; `PQC_*` queue-cache configuration; `ARB_*` arbitration weights/credits/choices; `ARC_CQ_*` ARC-facing CQ; and low-level diagnostics/perf/rate-limit registers near the end.

Dependencies: this address map is complemented by `nic0_qm0_cgm_regs.h` for clock gating and `nic0_qm_arc_aux0_regs.h` for embedded ARC auxiliary control. `gaudi2_regs.h` later derives generic QM offsets from analogous PDMA blocks, not from this file directly.

Integration role: programs NIC-side work submission/completion plumbing. It is the core register surface for queue setup, doorbell/message routing, completion tracking, and arbitration within the NIC QM pipeline.

Risks: very dense, repeated register patterns invite off-by-one queue selection bugs. There are multiple queue domains (`PQ`, `CQ`, `ARC_CQ`, `PQC`) and message bases/fence counters per queue index, so code must keep index-space conventions straight. No field masks are included here.

Study notes: group the map mentally by pipeline stage: global config, producer queues, completion queues, CP messaging/fences, arbitration, ARC CQ, then diagnostics. The suffix `_0.._4` indicates per-CQ/CP slots; `_0.._3` often indicates four producer queues.

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/nic0_qm_arc_aux0_regs.h`
Purpose: auto-generated register map for the ARC auxiliary block attached to NIC0 QM (`QMAN_ARC_AUX`).

Important symbols/configuration: covers ARC run/halt/reset (`RUN_HALT_REQ/ACK`, `ARC_RST*`), memory window bases for SRAM/PCIe/HBM, context IDs and offsets, software interrupts, SEI/REI/ECC reporting, scratchpads, CBU/LBU AXI override knobs, DCCM queue descriptors/occupancy/drop policy, LBW/CBU fork windows, ARC region configuration, DCCM termination control, and ordering control.

Dependencies: logically paired with `nic0_qm0_regs.h`; many register names mirror the PDMA ARC auxiliary block, indicating a common ARC/QMAN firmware control pattern.

Integration role: gives the host control over the embedded ARC firmware environment behind the NIC queue manager, including boot vectoring, interrupt injection, queue-backed messaging, and bus attribute overrides.

Risks: many registers affect protection, response forcing, and address translation windows; misuse could mask real errors or route traffic incorrectly. Because this is firmware-adjacent control, ordering between reset, region setup, and queue enabling likely matters even though sequencing is not documented here.

Study notes: the most reusable clusters are ARC lifecycle control, SEI/ECC diagnostics, and DCCM queue management. The parallelism with `pdma0_qm_arc_aux_regs.h` suggests a shared internal ARC control model across engines.

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/nic0_qpc0_regs.h`
Purpose: auto-generated register map for NIC queue-pair controller (`NIC_QPC`), a much higher-level NIC datapath/control block than the QM.

Important symbols/configuration: request/response QPC cache control and base addresses; error FIFO configuration; gateway data/masks for indirect programming; congestion-control (`CC_*`) tuning tables and thresholds; doorbell FIFO overrides/config; security/privilege doorbell masks; interrupt base/data and cause/mask/enable registers; event/congestion queue bases and indices; explicit QMAN doorbell registers; work-queue base/size/MMU-bypass programming for TX/RX; watchdog/rollback/timeout counters; linear and multi-stride WQE template registers.

Dependencies: independent address map, but clearly integrates with queue managers via `QMAN_DOORBELL` and with host/NIC memory setup via base-address and MMU-bypass registers.

Integration role: controls queue-pair state, event queues, congestion behavior, doorbells, and WQE formatting for the NIC transport engine. It sits above raw queue-manager mechanics and closer to NIC protocol execution.

Risks: large amount of policy state with many indexed tables; programming mistakes could manifest as lost doorbells, bad CQ handling, or congestion instability. Security-sensitive doorbell and privilege registers are visible but not field-decoded here.

Study notes: split the file into domains when reading: QPC caches/errors, gateway/indirect access, CC tuning tables, doorbell FIFO/security, interrupts/event queues, TX/RX WQ setup, then WQE template blocks.

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/nic0_umr0_0_completion_queue_ci_1_regs.h`
Purpose: tiny auto-generated register map for one completion-queue consumer-index aperture.

Important symbols/configuration: `CQ_NUMBER` and `CQ_CONSUMER_INDEX`.

Dependencies: likely used with NIC/QPC/QM completion handling, but the file itself is isolated.

Integration role: provides a narrow MMIO window to advance or report a CQ consumer index for a specific UMR instance.

Risks: sparse aperture implies strong binding to a specific queue/address slice; wrong instance mapping would update the wrong CQ.

Study notes: treat this as a specialized MMIO doorbell/status window rather than a full functional block.

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/nic0_umr0_0_unsecure_doorbell0_regs.h`
Purpose: auto-generated register map for an unsecure NIC doorbell aperture.

Important symbols/configuration: four 32-bit doorbell words, `UNSECURE_DB_FIRST32` through `FOURTH32`.

Dependencies: likely paired with NIC QPC doorbell configuration and security policy.

Integration role: host-visible write portal for posting doorbells/messages into NIC logic without secure privilege routing.

Risks: security boundary is explicit in the block name; software must ensure only intended paths use this aperture. Multiword doorbells require correct write ordering/protocol outside this file.

Study notes: this is an endpoint MMIO window, not a descriptive control block.

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/pcie_aux_regs.h`
Purpose: auto-generated MMIO map for the PCIe auxiliary control block.

Important symbols/configuration: APB timeout and SW general-purpose registers; PHY init; BAR start/limit programming; bus-master/memory-space enables; Max Read Request/Max Payload/ExtTag/RCB controls; hot-plug and FLR-related controls; LTSSM and PM state/status; DBI access helpers; extensive diagnostic status buses; RAS descriptor info; PERST and PHY reset related controls.

Dependencies: complements `pcie_dbi_regs.h` and `pcie_wrap_regs.h`; represents operational control/status around the PCIe core rather than standard config-space layout.

Integration role: likely used during PCIe bring-up, reset sequencing, BAR/window setup, power management, FLR handling, and health diagnostics.

Risks: these registers control fundamental enumeration/link behavior. Misprogramming BARs, link state, or bus-master enables can break host access entirely. Many control bits correspond to hardware state machines not explained in this header.

Study notes: separate “bring-up/config” registers from “status/diagnostics” registers. DBI-related helpers here probably exist to mediate access to the config-space-style registers in `pcie_dbi_regs.h`.

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/pcie_dbi_regs.h`
Purpose: auto-generated register map for PCIe DesignWare-style DBI/configuration space.

Important symbols/configuration: standard PCI config header registers (vendor/device ID, command/status, BARs, MSI/MSI-X capability); PCIe capability/device/link control and status; AER, LTR, vendor-specific and RAS descriptors; Gen3/Gen4/16GT/s link tuning; PHY viewport; margining; event counters; error injection; many Synopsys platform/debug/control registers.

Dependencies: complements `pcie_aux_regs.h` for out-of-band control and `pcie_wrap_regs.h` for wrapper/integration behavior.

Integration role: exposes the internal PCIe config and capability space the driver/firmware can manipulate during initialization or diagnostics, especially when DBI write-disable is relaxed via AUX.

Risks: mixes standard PCIe semantics with vendor-specific DW PCIe control. Code must distinguish true config-space behavior from wrapper-only side effects. Write access to link-training and PHY controls is highly sensitive.

Study notes: useful anchor points are the standard PCIe register names early in the file; later sections trend toward controller-implementation details rather than PCI spec abstractions.

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/pcie_dec0_cmd_masks.h`
Purpose: field-mask header for the PCIe-side decoder command block (`VSI_CMD`), describing software-visible `SWREG*` layout.

Important symbols/configuration: version/build metadata in `SWREG0/1`; interrupt source/gating in `SWREG2/25`; execution counters/address/length in `SWREG3-5` and `20-22`; AXI traffic counters in `SWREG6-14`; detailed bus handshake/work-state bits in `SWREG15`; trigger/reset/clock-gating/abort control in `SWREG16`; IRQ cause/enable in `SWREG17/18`; timeout configuration in `SWREG19`; AXI IDs, burst length, and command swap in `SWREG23`; dummy registers in `SWREG64-67`.

Dependencies: pairs directly with `pcie_dec0_cmd_regs.h`, which supplies raw addresses.

Integration role: allows driver code to program and decode a command-execution micro-engine reachable from PCIe, including start/reset, buffer execution address, IRQ policy, and runtime counters.

Risks: many control bits have low-level engine semantics; combining reset/abort/clock-gate bits incorrectly could wedge the engine. The handshake-state exposure in `SWREG15` is diagnostic but easy to misread without protocol context.

Study notes: this file is more valuable than the raw-address file for understanding behavior. The `SWREG16-23` cluster looks like the operational programming interface; the lower-numbered stats help with telemetry and debugging.

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/pcie_dec0_cmd_regs.h`
Purpose: address map for the PCIe decoder command block’s `SWREG*` registers.

Important symbols/configuration: defines absolute addresses for `SWREG0-26` and `SWREG64-67`.

Dependencies: semantic meaning comes almost entirely from `pcie_dec0_cmd_masks.h`.

Integration role: provides the concrete MMIO endpoints for the command/IRQ/timeout/buffer-control interface described by the masks header.

Risks: without the mask header this file is opaque; callers should not hardcode magic offsets independently of the field definitions.

Study notes: read this together with the masks file; the register numbering is sparse but still contiguous enough to suggest a compact mailbox/control register block.

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/pcie_vdec0_brdg_ctrl_axuser_dec_regs.h`
Purpose: AXUSER override/configuration registers for the PCIe VDEC bridge’s decoder path.

Important symbols/configuration: exposes HB/LB transaction attributes: ASID, MMU bypass, strong ordering, no-snoop, write reduction, RD atomic, QoS, emem/page/core tags, end-to-end coord, read/write override words, LB coord/lock/override.

Dependencies: one of several nearly identical AXUSER blocks for different VDEC/MSI-X traffic classes.

Integration role: lets software stamp or override AXI sideband attributes on decoder-generated PCIe/VDEC bridge traffic.

Risks: attribute overrides can alter coherency, security, translation, and routing behavior. Consistency across read/write overrides matters.

Study notes: compare with the `MSIX_*` AXUSER headers; only the traffic source differs.

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/pcie_vdec0_brdg_ctrl_axuser_msix_abnrm_regs.h`
Purpose: AXUSER attribute registers for abnormal MSI-X flow in the PCIe VDEC bridge.

Important symbols/configuration: same HB/LB attribute set as the decoder AXUSER block.

Dependencies: tied to the abnormal interrupt path; complements masks/registers in the main bridge-control block.

Integration role: allows MSI-X abnormal-event traffic to carry dedicated translation/order/QoS metadata.

Risks: path-specific overrides can make interrupt behavior diverge subtly from normal flows.

Study notes: structurally identical template block; only the address region and traffic class name change.

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/pcie_vdec0_brdg_ctrl_axuser_msix_l2c_regs.h`
Purpose: AXUSER attribute block for L2C MSI-X flow through the PCIe VDEC bridge.

Important symbols/configuration: same ASID/MMU/QoS/order/override register set.

Dependencies: part of the VDEC bridge interrupt-routing subsystem.

Integration role: specializes AXI sideband attributes for L2C-related MSI-X traffic.

Risks: same override/security risks as the other AXUSER headers.

Study notes: the repeated AXUSER schema across files suggests common helper code could program them generically with different bases.

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/pcie_vdec0_brdg_ctrl_axuser_msix_nrm_regs.h`
Purpose: AXUSER attribute block for normal MSI-X flow in the PCIe VDEC bridge.

Important symbols/configuration: same HB/LB sideband attribute registers and override words as sibling AXUSER blocks.

Dependencies: complements normal interrupt-flow control in the bridge.

Integration role: configures translation/coherency metadata on standard MSI-X traffic.

Risks: mismatched settings versus abnormal/VCD/L2C paths could complicate debugging and security posture.

Study notes: same structural template; only traffic-class naming differs.

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/pcie_vdec0_brdg_ctrl_axuser_msix_vcd_regs.h`
Purpose: AXUSER attribute block for VCD MSI-X flow in the PCIe VDEC bridge.

Important symbols/configuration: same standard AXUSER control set.

Dependencies: tied to VCD interrupt traffic in the bridge-control complex.

Integration role: controls how VCD-originated MSI-X transactions are tagged on the bus.

Risks: same as sibling AXUSER blocks; especially sensitive if ASID/MMU-bypass settings differ from other interrupt sources.

Study notes: together, the five AXUSER headers describe a policy matrix for decoder and per-interrupt-class traffic.

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/pcie_vdec0_brdg_ctrl_masks.h`
Purpose: field-mask header for the PCIe VDEC bridge-control block, giving semantic meaning to the raw bridge registers.

Important symbols/configuration: masks for clock gating and idle detection; graceful stop; very large `CAUSE_INTR` bitmap covering MSI-X/APB/decoder/LBW/HBW/AXI-violation/SPI events; masks for HBW/LBW AXI violation causes and clear bits; GIC interrupt masks; PROT/AXSIZE legality configuration; per-flow interrupt mask, APB write target/data, completion-queue HBW address, MSI-X LBW address/data, wait counters and stats for VCD/L2C/NRM/ABNRM paths; AXI split configuration and error ID; hardware event, termination response, and last-violating-address reporting.

Dependencies: pairs with `pcie_vdec0_brdg_ctrl_regs.h`. Several fields correspond conceptually to the AXUSER blocks and decoder command block.

Integration role: makes the bridge block programmable for interrupt routing, protocol enforcement, AXI split behavior, statistics, graceful shutdown, and fault capture.

Risks: this is a security and reliability hotspot. Many fields control protocol legality and error masking; careless masking can hide violations. Per-flow wait/stat counters indicate performance tuning knobs that may affect latency.

Study notes: the most important clusters are `CAUSE_INTR`, `*_AXI_VIOL_*`, per-flow `*_MSIX_*` programming, and `AXI_SPLIT_CFG`. This file explains what the bridge actually does far better than the raw address map.

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/pcie_vdec0_brdg_ctrl_regs.h`
Purpose: raw address map for the PCIe VDEC bridge-control block.

Important symbols/configuration: addresses for control/status groups mirrored by the masks file: clock gating, idle/graceful control, interrupt cause/mask, protocol settings, trace counters, per-flow interrupt/APB/MSI-X programming, AXI split control, termination responses, and last offending addresses.

Dependencies: semantic interpretation comes from `pcie_vdec0_brdg_ctrl_masks.h`; nearby AXUSER headers model sideband configuration for the flows controlled here.

Integration role: concrete MMIO programming surface for the PCIe VDEC bridge.

Risks: because the block spans fault handling, interrupt delivery, and protocol checking, writes here can change both observability and behavior.

Study notes: best consumed together with the masks file; the file layout shows natural subregions for VCD, L2C, NRM, and ABNRM paths.

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/pcie_vdec0_ctrl_special_regs.h`
Purpose: auto-generated “special registers” block for PCIe VDEC control, mostly privilege/security/ECC/global-error plumbing.

Important symbols/configuration: global privilege slots `GLBL_PRIV_0..31`; memory gateway, memory count, ECC select/control/masks/status/address; global error mask/address/cause; spare registers; global security slots `GLBL_SEC_0..31`.

Dependencies: no mask header is shown here, so callers need external field knowledge or use these as opaque provisioning registers.

Integration role: likely used for low-level privileged setup, SRAM/ECC maintenance, and capture of access-control or memory faults inside the VDEC special block.

Risks: these registers appear security-critical. Global privilege/security arrays and ECC inject/clear/status plumbing are dangerous to program without exact documentation.

Study notes: the symmetry with `pcie_wrap_special_regs.h` and PDMA special-mask patterns suggests a common “special_regs” hardware template across blocks.

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/pcie_wrap_regs.h`
Purpose: large auto-generated register map for the PCIe wrapper/integration block around the core controller.

Important symbols/configuration: interrupt-generation masks/timers, MSI-X gateway/table, VUART apertures, host-access termination, illegal-LBW request capture, outbound address and LBW gateway windows, P2P routing table and enablement, GIC terminate controls, AXI split and drain machinery, PCIe master-side override knobs (`CACHE/LOCK/PROT/ARUSER/AWUSER/MAX_OUTSTAND`), PHY/core base addresses, PMMU/PSOC integration, ASID modification windows, trace control, and drain fault stamps.

Dependencies: complements `pcie_aux_regs.h`, `pcie_dbi_regs.h`, and `pcie_wrap_special_regs.h`. This is the integration glue rather than pure PCIe-core config.

Integration role: host-side bridge and wrapper control for MSI/MSI-X routing, low-bandwidth gateway access, P2P filtering, AXI drain/recovery, illegal-access trapping, and system integration with PSOC/PMMU.

Risks: very broad blast radius. P2P tables, outbound translations, AXI drain controls, and host termination settings can change host-device visibility and recovery behavior. Many registers look like bring-up or failure-recovery controls rather than routine fast-path programming.

Study notes: mentally separate the wrapper into interrupt/MSI gateway logic, LBW gateway/host-access plumbing, P2P policy, AXI split/drain/recovery, and system-integration controls.

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/pcie_wrap_special_regs.h`
Purpose: special-register companion block for the PCIe wrapper.

Important symbols/configuration: same template as VDEC special regs: `GLBL_PRIV_*`, memory gateway and ECC controls/status, global error mask/address/cause, spare regs, `GLBL_SEC_*`.

Dependencies: closely tied to `pcie_wrap_regs.h`; no field-mask file is included in this prompt.

Integration role: likely supports privileged provisioning, ECC management, and access-fault reporting for wrapper-local memories/registers.

Risks: security/ECC configuration without field documentation is error-prone. Because this sits at the PCIe wrapper boundary, faults here may affect host accessibility.

Study notes: another instance of the shared “special_regs” pattern used across Gaudi2 IP blocks.

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/pdma0_core_ctx_axuser_regs.h`
Purpose: AXUSER sideband-attribute registers for PDMA0 core context traffic.

Important symbols/configuration: standard HB/LB AXUSER knobs: ASID, MMU bypass, strong order, no-snoop, write reduction, read atomic, QoS, core/page tagging, E2E coord, override words, LB coord/lock/override.

Dependencies: complements PDMA core/context programming in `pdma0_core_ctx_regs.h` and `pdma0_core_regs.h`.

Integration role: lets software define how PDMA context-generated memory transactions are tagged for translation, coherency, and routing.

Risks: wrong ASID/MMU-bypass or ordering attributes can corrupt address-space isolation or memory semantics.

Study notes: same AXUSER template appears throughout the ASIC; good candidate for shared helper abstractions.

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/pdma0_core_ctx_regs.h`
Purpose: context-descriptor programming surface for PDMA0 DMA operations.

Important symbols/configuration: rate limiting and power loopback; tensor-engine row count; context index/auto-increment; control register; multi-dimensional source/destination sizes and strides; completion write address/data; source/destination offsets and bases; final `COMMIT` register.

Dependencies: works with PDMA core global registers (`pdma0_core_regs.h`) and AXUSER attributes (`pdma0_core_ctx_axuser_regs.h`).

Integration role: describes individual DMA transfer contexts, including linear/strided geometry, base pointers, completion writeback, and commit semantics.

Risks: many related size/stride/base fields must be programmed consistently. The presence of indexed context selection suggests races are possible if host code updates the wrong active context slot.

Study notes: this is the per-transfer/per-context programming model, while `pdma0_core_regs.h` is the engine-global policy/status plane.

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/pdma0_core_masks.h`
Purpose: field-mask header for the PDMA0 core engine, giving semantic meaning to engine-global control, status, error, debug, and power-loopback registers.

Important symbols/configuration: enable/halt/flush in `CFG_0/1`; protection and clock gating; HBW/LBW read/write max outstanding, sizes, cache hints, inflights, rate limiting; completion write AWUSER; error config/cause; engine busy/halt status; diagnostic context/address selectors; power-loopback control/status; deep debug fullness/FSM bits; E2E credit forcing; L2H compare/mask; idle indication mask.

Dependencies: pairs with `pdma0_core_regs.h`; `gaudi2_regs.h` derives useful offsets from some of these base registers.

Integration role: essential for initializing the PDMA engine, setting bus policy, reading live status, and decoding engine/fabric faults.

Risks: multiple performance and correctness knobs coexist here. For example, cache, outstanding-count, and rate-limit settings affect throughput; halt/flush/prot/err-stop bits affect recovery semantics. Error-cause decoding is necessary to avoid masking true fabric issues.

Study notes: most operationally critical fields are `CFG_1`, read/write HBW/LBW tuning, `ERR_CFG/CAUSE`, `STS0/1`, and the debug/status selectors. This file is the best high-level behavioral description of PDMA in the prompt.

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/pdma0_core_regs.h`
Purpose: raw register address map for the PDMA0 core engine.

Important symbols/configuration: addresses for core enable/protection/clocking, HBW/LBW read/write tuning, error reporting, status selectors, power loopback, debug state, E2E credit forcing, L2H compare/mask, idle/APB enabler.

Dependencies: semantic details come from `pdma0_core_masks.h`; per-context programming lives in `pdma0_core_ctx_regs.h`.

Integration role: concrete MMIO surface for engine-wide DMA policy and diagnostics.

Risks: opaque without masks; should be used through helpers aware of the field layouts.

Study notes: line up this file with the masks header to map address groups to behavior.

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/pdma0_core_special_masks.h`
Purpose: field-mask header for the PDMA0 core “special registers” template, covering privilege, ECC, memory-gateway, and global error signaling.

Important symbols/configuration: privilege/security value fields; memory gateway request format (`ADDR`, `MID`, `WNR`, `VLD`); memory count/ECC select/control; ECC error status and address; global APB/ext access error mask and cause bits; spare/security fields.

Dependencies: describes a special-register block that is not shown here as a raw `*_regs.h`, but follows the same template as PCIe/VDEC special blocks.

Integration role: enables software to perform low-level SRAM/ECC tests, inspect access faults, and control privilege/security special-register behavior for PDMA core internals.

Risks: this is privileged maintenance/debug plumbing. ECC inject/clear bits and APB/ext security-error masks can easily hide or create test-only conditions.

Study notes: the `MEM_GW_REQ` encoding is the most structurally informative part; it implies indirect access into internal memories via address/MID/write-valid transactions.

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/pdma0_qm_arc_aux_regs.h`
Purpose: ARC auxiliary register map for the PDMA0 queue manager.

Important symbols/configuration: nearly identical to NIC QM ARC AUX: ARC lifecycle control, memory window bases, context IDs, SW interrupts, SEI/REI/ECC status, scratchpads, CBU/LBU AXI overrides, DCCM queue management, fork windows, ARC region config, DCCM termination/security, AXI ordering control.

Dependencies: complements PDMA QM registers not included in this subset, and matches the generic ARC-related offsets derived in `gaudi2_regs.h`.

Integration role: controls the embedded ARC associated with PDMA’s queue manager, including boot/setup, firmware communication queues, and bus-side overrides.

Risks: same as other ARC AUX blocks: sequencing and protection attributes are sensitive, and multiple registers can force responses or remap windows.

Study notes: useful to compare against `nic0_qm_arc_aux0_regs.h`; the repeated design indicates a reusable programming model for all QMAN ARC instances.

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/pdma0_qm_axuser_nonsecured_regs.h`
Purpose: AXUSER sideband-attribute block for non-secured PDMA0 QM traffic.

Important symbols/configuration: standard HB/LB sideband fields plus override words.

Dependencies: sister block to `pdma0_qm_axuser_secured_regs.h`; likely selected based on queue security domain.

Integration role: allows separate bus-attribute policy for non-secured QM accesses.

Risks: security split is explicit; mixing secured/non-secured programming paths would undermine intended isolation.

Study notes: another instance of the standard AXUSER register template.

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/pdma0_qm_axuser_secured_regs.h`
Purpose: AXUSER sideband-attribute block for secured PDMA0 QM traffic.

Important symbols/configuration: same ASID/MMU/QoS/override register set as the non-secured variant.

Dependencies: paired with the non-secured block and the PDMA QM engine.

Integration role: separates attribute policy for secured queue-manager transactions.

Risks: secured and non-secured attribute programming must remain intentionally distinct, especially around ASID/MMU bypass and ordering.

Study notes: expect software to share programming code between secure/non-secure bases with different policy inputs.

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/pdma0_qm_cgm_regs.h`
Purpose: auto-generated clock-gating register map for PDMA0 queue manager.

Important symbols/configuration: only `CFG`, `STS`, `CFG1`.

Dependencies: lightweight companion to the PDMA QM functional block.

Integration role: used to inspect or tune QMAN clock-gating for PDMA traffic.

Risks: limited visibility here; field semantics are absent in this subset.

Study notes: functionally analogous to `nic0_qm0_cgm_regs.h`, reinforcing the common QMAN block structure across engines.
