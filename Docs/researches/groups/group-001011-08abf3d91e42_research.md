## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/tpc0_cmdq_masks.h`
Purpose: auto-generated bitfield definitions for the Goya `TPC0_CMDQ` block. It describes how software should pack/unpack control, status, queue, DMA, and fence-related MMIO registers.

Important symbols/configuration: `TPC0_CMDQ_GLBL_CFG0/1_*` gate PQF/CQF/CP/DMA enable, stop, and flush behavior; `*_GLBL_PROT_*` and `*_GLBL_ERR_CFG_*` define protection and stop-on-error policy; `CQ_*` fields describe completion queue pointer/size/control and rate limiting; `CP_MSG_BASE*`, `CP_LDMA_*`, `CP_FENCE*`, and `CP_STS_*` expose command processor messaging, local DMA offsets, fence counters, and execution readiness.

Dependencies/integration role: meant to pair with the register-address header for this same block and be consumed by low-level MMIO code that writes `mmTPC0_CMDQ_*` registers. The naming convention is stable and machine-generated, which is important for ABI-like register programming.

Risks: no type safety or helper macros, so callers must shift/mask correctly; many fields are full-width `0xFFFFFFFF`, making accidental raw writes easy; protection/error bits can materially change fault handling; queue and LDMA programming errors would be hard to debug without matching status register reads.

Study notes: this header shows the command queue micro-architecture clearly: global control -> CQ state -> CP message/LDMA/fence state. `CP_CURRENT_INST_{LO,HI}` and `GLBL_STS1` are useful landmarks when tracing command execution failures.

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/tpc0_cmdq_regs.h`
Purpose: auto-generated MMIO base offsets for the `TPC0_CMDQ` register block.

Important symbols/configuration: register map starts at `mmTPC0_CMDQ_GLBL_CFG0 = 0xE09000`; CQ registers occupy the `0xE090B0` region; CP messaging/fence/LDMA registers are around `0xE09120`-`0xE09188`; buffer inspection registers are at `0xE09308` and `0xE0930C`.

Dependencies/integration role: this file is the address side of the `TPC0_CMDQ` interface and is expected to be used together with `tpc0_cmdq_masks.h`. It is part of the hardware/software contract for direct register access.

Risks: the file exposes only raw addresses, so misuse depends entirely on the caller choosing the right width/order and mask definitions; address-family similarity with `TPC1/2/3_CMDQ` increases the risk of programming the wrong engine instance.

Study notes: the offsets show a compact, regular block layout. Comparing this map with the mask header is enough to reconstruct the full programming surface for one command queue instance.

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/tpc0_eml_cfg_masks.h`
Purpose: auto-generated bitfield definitions for `TPC0_EML_CFG`, which appears to be a TPC debug/trace/emulation configuration block.

Important symbols/configuration: `DBG_CNT_*` controls debug entry/exit, single-step, core reset, and cache invalidation; `DBG_STS_*` reports debug mode and idle causes; large families like `DBG_PADD_*`, `DBG_VPADD_*`, `DBG_SPADD_*`, `DBG_AGUADD_*`, `DBG_AXIHBWADD_*`, `DBG_AXILBWADD_*`, `DBG_SPDATA_*`, and `DBG_AXI*DATA_*` define programmable address/data watchpoints with counters and match thresholds; `RTTCONFIG`, `RTTPREDICATE`, and `RTTTS` configure trace generation and intervals; `DBG_INST_INSERT_*` supports debug instruction injection.

Dependencies/integration role: intended for code that configures low-level TPC debug instrumentation against the corresponding `regs` file. The repeated field families imply arrayed hardware resources even though the masks are per-register-template rather than per-index.

Risks: this surface is powerful and easy to misuse; debug entry/reset/cache invalidation bits can disrupt execution; several enable bits combine with read/write qualifiers, so partial programming may silently monitor the wrong traffic; some symbol naming is slightly irregular (`DBG_AXIHBWDAT_COUNT_MATCH`), which raises generator-quality and caller-attention concerns.

Study notes: this header is best read as a schema for multiple programmable probes. The main conceptual groups are core debug control, address/data watchpoints, runtime trace triggers, and instruction injection.

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/tpc0_eml_cfg_regs.h`
Purpose: auto-generated MMIO register addresses for the `TPC0_EML_CFG` debug/trace block.

Important symbols/configuration: `mmTPC0_EML_CFG_DBG_CNT`/`DBG_STS` anchor the block at `0x3040000`; there are repeated indexed register banks for physical, virtual, scratchpad, AGU, AXI HBW/LBW address probes; `DBG_AXIHBWDATA_0..31` indicates a wide capture/data window; trace controls live at `0x3040300+`; instruction insertion slots `DBG_INST_INSERT_0..7` end at `DBG_INST_INSERT_CTL`.

Dependencies/integration role: pairs naturally with `tpc0_eml_cfg_masks.h`. This is a dense hardware debug register map likely used only by specialized bring-up, validation, or crash-analysis code.

Risks: the sheer number of sequential registers makes off-by-one index bugs likely; wide replicated banks imply callers need their own indexing conventions since the header provides only flattened register names; debug features can be intrusive.

Study notes: the address layout is highly regular and grouped by probe type, which suggests the generator followed hardware table descriptions directly. `0x30403xx` is the compact trace/instruction-control subregion.

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/tpc0_nrtr_masks.h`
Purpose: auto-generated bitfield definitions for `TPC0_NRTR`, labeled `IF_NRTR`, likely a network/router-style fabric interface for TPC0.

Important symbols/configuration: `HBW_MAX_CRED` and `LBW_MAX_CRED` split credits across write/read request/response channels; `DBG_[E/W/N/S/L]_ARB*` expose arbitration choices and maximum credits per direction; `SPLIT_*` fields configure ordering, default mesh, rate limiting, saturation, and timeout behavior; `HBW_RANGE_*` and `LBW_RANGE_*` define address range hit/mask/base filters; `RGLTR_*` and scramble bits enable regulatory/test and address scrambling behavior.

Dependencies/integration role: pairs with the `tpc0_nrtr_regs.h` address map and would be used by low-level fabric tuning or bring-up code for the TPC interconnect path.

Risks: ordering bits (`FORCE_WAK_ORDER`, `FORCE_STRONG_ORDER`) and rate-limit parameters can change correctness/performance tradeoffs; credit and range programming mistakes may starve traffic or route it incorrectly; some naming appears typo-prone (`WPLIT_WR_TST_TOLEN`), so grep-based reuse may miss it.

Study notes: this header is organized around three themes: arbitration/credits, split transaction control, and address-range classification. It looks like policy/control rather than functional compute configuration.

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/tpc0_nrtr_regs.h`
Purpose: auto-generated MMIO addresses for the `TPC0_NRTR` interface/router block.

Important symbols/configuration: credit registers begin at `0xE00100`; debug arbitration windows sit in `0xE00300`; split-transaction controls occupy `0xE00400` onward; there are 8 HBW range slots (`MASK/BASE _0..7`) and 16 LBW range slots (`MASK/BASE _0..15`); control ends with regulator and scramble registers at `0xE00590` and `0xE00600+`.

Dependencies/integration role: address companion to `tpc0_nrtr_masks.h`. It defines the concrete per-instance MMIO map for fabric-control programming.

Risks: indexed range tables are flattened into unique names, so callers must impose their own iteration logic; a wrong instance base would program the wrong TPC fabric block with valid-looking values.

Study notes: the register layout mirrors the conceptual groups in the mask header and makes the hardware resource counts explicit: 10 split coefficients, 8 HBW regions, 16 LBW regions.

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/tpc0_qm_masks.h`
Purpose: auto-generated bitfield definitions for `TPC0_QM`, labeled `QMAN`, the queue manager block for TPC0.

Important symbols/configuration: `GLBL_CFG*`, `GLBL_PROT`, `GLBL_ERR_CFG`, and status fields match the command-queue style global control plane; `PQ_*` fields describe producer queue base/size/indices, push descriptors, inflight counters, and rate limiting; `CQ_*` defines the completion queue with a nearly identical structure; CP/LDMA/fence/status fields mirror the command processor control surface also seen in `CMDQ`.

Dependencies/integration role: used with `tpc0_qm_regs.h` to program the queue manager MMIO interface. The structural similarity with `TPC0_CMDQ` suggests common firmware/driver abstractions can target both blocks.

Risks: two queue domains exist here (`PQ` and `CQ`), so using the wrong macro family is easy; direct manipulation of queue indices and push descriptors is error-prone; protection and error-stop policies can stall the block if misconfigured.

Study notes: this header effectively documents the full queue manager programming model: global enable/error behavior, producer queue submission path, completion queue handling, then CP support plumbing.

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/tpc0_qm_regs.h`
Purpose: auto-generated MMIO addresses for the `TPC0_QM` queue manager block.

Important symbols/configuration: global registers start at `0xE08000`; producer queue registers span `0xE08060`-`0xE080AC`; completion queue registers follow in `0xE080B0`-`0xE080FC`; CP/LDMA/fence registers are in the `0xE08120` range; PQ/CQ buffer peek registers are at `0xE08300` and `0xE08308`.

Dependencies/integration role: register-address companion to `tpc0_qm_masks.h`. This is the concrete per-engine map for queue submission and completion handling.

Risks: close address proximity between PQ and CQ sub-blocks makes wrong-register writes plausible; the map is very similar to `TPC1/2_QM`, so engine-index mistakes are a practical hazard.

Study notes: the layout is regular enough that a driver likely computes families of operations over these offsets, even though this header itself is fully flattened and literal.

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/tpc1_cfg_regs.h`
Purpose: auto-generated MMIO addresses for the main `TPC1_CFG` block, covering tensor descriptors, kernel launch state, TPC execution control, and test/config registers for TPC instance 1.

Important symbols/configuration: there are two large descriptor banks, `KERNEL_TENSOR_0..7_*` and `QM_TENSOR_0..7_*`, each with base address, padding, config, and five dimensions of size/stride/base-offset; kernel launch control includes `KERNEL_KERNEL_BASE_ADDRESS_{LOW,HIGH}`, `TID_BASE/SIZE_DIM_*`, `KERNEL_SRF_0..31`, `KERNEL_CONFIG`, and `SYNC_OBJECT_MESSAGE`; runtime control/status registers include `TBUF_BASE_ADDR_*`, `SEMAPHORE`, flags, `STATUS`, `TPC_CMD`, `TPC_EXECUTE`, `TPC_STALL`, instruction cache base, interrupt cause/mask, and `TSB_CONFIG`; MBIST registers finish the block.

Dependencies/integration role: this is a register map only; field meanings are not present here, so code needs a matching masks/header elsewhere to safely program individual bits. It is the central ABI-like definition for configuring one TPC engine’s compute payload and control state.

Risks: only raw addresses are provided, so all semantic knowledge must come from external masks/specs; the repeated tensor layout is easy to index incorrectly; kernel and QM descriptor banks are structurally similar but distinct, inviting mix-ups; full engine control registers (`TPC_EXECUTE`, `TPC_STALL`) are high impact.

Study notes: the register naming reveals the high-level launch model: program tensor descriptors, set thread-ID ranges and scalar registers, then drive execution via control/status registers. `QM_TENSOR_*` suggests a second descriptor view or queue-manager-fed path alongside direct kernel descriptors.

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/tpc1_cmdq_regs.h`
Purpose: auto-generated MMIO addresses for the `TPC1_CMDQ` command queue block.

Important symbols/configuration: the map mirrors `TPC0_CMDQ`, with globals at `0xE49000`, CQ control/status at `0xE490B0`-`0xE490FC`, CP messaging and fence registers at `0xE49120`-`0xE49188`, and CQ buffer inspection at `0xE49308/0xE4930C`.

Dependencies/integration role: depends on external mask/field definitions not included in this work item for `TPC1_CMDQ`. It provides the per-instance address relocation for the same command-queue programming model used on other TPCs.

Risks: the absence of a paired `tpc1_cmdq_masks.h` in this subset means consumers must source bit definitions elsewhere; cross-instance copy/paste bugs are likely because the register names differ only by engine index and base addresses.

Study notes: compare against `TPC0_CMDQ` to see the invariant sub-structure. Only the MMIO base changes.

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/tpc1_qm_regs.h`
Purpose: auto-generated MMIO addresses for the `TPC1_QM` queue manager block.

Important symbols/configuration: same sub-blocks as `TPC0_QM`: global control/status, PQ registers (`0xE48060+`), CQ registers (`0xE480B0+`), CP/LDMA/fence/status (`0xE48120+`), and PQ/CQ buffer windows (`0xE48300+`).

Dependencies/integration role: address relocation for the same queue manager design used by other TPC instances. Field-level programming requires masks from a corresponding QM masks header outside this file.

Risks: queue-management code must keep instance base and queue family straight; raw address-only headers provide no guardrails around queue pointer or push descriptor formatting.

Study notes: this header is best understood as a clone of `TPC0_QM` with a new base address, which is useful when checking whether differences are architectural or merely per-instance placement.

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/tpc1_rtr_regs.h`
Purpose: auto-generated MMIO addresses for `TPC1_RTR`, labeled `TPC_RTR`, a fuller router/interconnect block than the earlier `NRTR` file.

Important symbols/configuration: it splits arbitration by bandwidth class and traffic type: HBW/LBW, RD_RQ/RD_RS/WR_RQ/WR_RS, each with directional arbitration registers; debug arbitration and max-credit registers exist separately; split-transaction, range-filter, regulator, and scramble sections mirror the shape seen in `TPC0_NRTR`; there are 8 HBW and 16 LBW range entries.

Dependencies/integration role: raw address map for per-TPC routing/fabric configuration. A masks companion is not in this subset, so field semantics must come from other headers.

Risks: this block has many near-identical directional/traffic-class registers, so programming the wrong lane or traffic type is easy; absence of masks here increases reliance on external documentation; routing and ordering misconfiguration can produce subtle data-path bugs rather than immediate faults.

Study notes: compared with `NRTR`, this file exposes a more decomposed router model with separate registers per traffic class instead of packed shared credit/arbitration fields.

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/tpc2_cfg_regs.h`
Purpose: auto-generated MMIO addresses for the main `TPC2_CFG` block, structurally matching `TPC1_CFG` for TPC instance 2.

Important symbols/configuration: repeated kernel and QM tensor descriptor banks (`0..7`, `DIM_0..4`), kernel base/TID/SRF/config/message registers, runtime control (`TPC_CMD`, `TPC_EXECUTE`, `TPC_STALL`, cache base, interrupts), and MBIST registers all reappear with base addresses shifted into the `0xE86xxx` range.

Dependencies/integration role: address-only per-instance map for compute configuration and launch. Any code using it will need field masks from other generated headers.

Risks: same risks as `TPC1_CFG`: huge flattened descriptor space, high chance of tensor-index/dimension-index confusion, and no local semantic guidance for control register bits.

Study notes: this file confirms that TPC configuration blocks are replicated almost identically across engines. Differences in behavior should not be inferred from these headers alone.

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/tpc2_cmdq_regs.h`
Purpose: auto-generated MMIO addresses for the `TPC2_CMDQ` block.

Important symbols/configuration: global command-queue controls start at `0xE89000`; CQ programming/status lives around `0xE890B0`; CP messaging, local DMA offsets, fences, and debug status are at `0xE89120`-`0xE89188`; CQ buffer inspection is at `0xE89308/0xE8930C`.

Dependencies/integration role: per-instance address map for the same CMDQ design already visible in `TPC0_CMDQ`. Requires external mask definitions for safe use.

Risks: raw MMIO access and strong similarity to other instances make engine-selection bugs and incorrect field packing the main hazards.

Study notes: useful mainly as an address relocation table; compare against `TPC0_CMDQ` when checking that driver code parameterizes instance base correctly.

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/tpc2_qm_regs.h`
Purpose: auto-generated MMIO addresses for the `TPC2_QM` queue manager block.

Important symbols/configuration: identical register families to `TPC0/1_QM`: global config/status, PQ submit path, CQ completion path, CP message/LDMA/fence support, and PQ/CQ buffer readback windows.

Dependencies/integration role: address companion for queue-management code targeting TPC2. No field masks are included here.

Risks: queue-family and instance confusion remain the main operational risk; address-only headers encourage magic-number-style usage unless wrapped by higher-level abstractions.

Study notes: another strong example of hardware replication by base-offset translation rather than per-instance layout changes.

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/tpc2_rtr_regs.h`
Purpose: auto-generated MMIO addresses for the `TPC2_RTR` router/fabric block.

Important symbols/configuration: same traffic-class decomposition as `TPC1_RTR`, with HBW/LBW and RD/WR request/response arbitration, debug arbiters, split configuration, 8 HBW range slots, 16 LBW range slots, regulator results, and scrambling control.

Dependencies/integration role: per-instance register map for routing/interconnect tuning on TPC2. Field-level use depends on masks not included here.

Risks: many repeated symbolic patterns mean the caller must be rigorous about indexing and traffic-direction selection; control knobs here likely affect data movement globally for the engine.

Study notes: structurally identical to `TPC1_RTR`; the main value of the file is the TPC2-specific base range (`0xE80100` onward).

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/tpc3_cfg_regs.h`
Purpose: auto-generated MMIO addresses for the main `TPC3_CFG` compute-configuration block.

Important symbols/configuration: mirrors the earlier CFG headers with 8 kernel tensor descriptors, 8 QM tensor descriptors, per-dimension size/stride/base-offset fields, kernel base/TID/SRF/config/message registers, execution control/status, interrupt control, cache and memory base settings, and MBIST registers.

Dependencies/integration role: per-instance address map for TPC3 compute programming. It is address-only and assumes external field definitions or hardcoded whole-register writes.

Risks: repeated descriptor structure remains the main source of programming error; there is no embedded indication of access width, reset value, or bit semantics; engine-control registers can stall or execute the core.

Study notes: the recurring CFG schema across TPC1/2/3 is a useful cue that driver code should be table-driven rather than hand-specialized per engine.

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/tpc3_cmdq_regs.h`
Purpose: auto-generated MMIO addresses for the `TPC3_CMDQ` command queue block.

Important symbols/configuration: same layout pattern as prior CMDQ blocks, with global control/status at `0xEC9000`, CQ programming at `0xEC90B0+`, CP messaging/LDMA/fences at `0xEC9120+`, and CQ buffer readback at `0xEC9308/0xEC930C`.

Dependencies/integration role: per-instance address map for command queue management on TPC3. It relies on a matching masks/spec source not included here.

Risks: practically all risks are integration risks: wrong-instance selection, wrong field definitions sourced elsewhere, or incorrect sequencing of CQ/CP programming.

Study notes: by this point the CMDQ pattern is fixed and only the base address changes. This file is mainly evidence of hardware replication and a concrete source of the TPC3 MMIO base.
