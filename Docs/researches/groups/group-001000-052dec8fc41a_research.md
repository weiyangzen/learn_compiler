## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/tpc7_cfg_regs.h`
- Purpose: auto-generated MMIO register address map for Gaudi `TPC7_CFG`, covering TPC7 kernel launch/configuration state and queue-manager-facing mirrors.
- Important symbols/config: dense `#define` block for `KERNEL_TENSOR_[0..15]` and `QM_TENSOR_[0..15]` windows, each with base address, padding, config, and per-dimension size/stride for 5 dims; kernel control registers like `mmTPC7_CFG_KERNEL_KERNEL_BASE_ADDRESS_*`, `TID_BASE/SIZE_DIM_[0..4]`, `KERNEL_CONFIG`, `KERNEL_ID`, `SRF_[0..31]`; runtime/status registers such as `TPC_CMD`, `TPC_EXECUTE`, `TPC_STALL`, `STATUS`, interrupt cause/mask, LUT base addresses, debug memory, MBIST, rate limits.
- Dependencies: standalone header; intended to be consumed by driver code that performs MMIO reads/writes using these absolute offsets.
- Integration role: this is the authoritative address namespace for programming one TPC engine instance on Gaudi, especially tensor descriptors, launch parameters, sync objects, and low-level diagnostics.
- Risks: no field masks here, only raw offsets, so correctness depends on matching companion mask headers or hardware docs; visible typo in `ICACHE_BASE_ADDERESS_*` becomes ABI-like and must be used consistently; auto-generated file means manual fixes should happen at the generator/source, not here.
- Study notes: the file is structurally split into a “kernel view” and a “QM view”; repeated tensor blocks imply descriptor programming is table-driven in higher layers.

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/tpc7_qm_regs.h`
- Purpose: auto-generated register address map for `TPC7_QM`, the queue manager attached to TPC7.
- Important symbols/config: global QMAN control/status (`GLBL_CFG*`, `GLBL_PROT`, `GLBL_ERR_CFG`, secure/non-secure props); producer queue state for four PQs (`PQ_BASE`, `PQ_SIZE`, `PI`, `CI`, `CFG`, status); completion queues for five CQs (`CQ_CFG*`, pointers, sizes, control, status, IFIFO counters); command processor state (`CP_MSG_BASE*`, LDMA offsets, fences, barriers, current instruction, debug, AXUSER fields); arbitration (`ARB_*` weights, credits, offsets, error status); clock gating and rate limiting (`CGM_*`, `HBW/LBW_*`); indirect gateway APB and error capture registers.
- Dependencies: standalone address header; logically pairs with field-mask headers and queue-manager enable/error macros elsewhere.
- Integration role: defines the programmable submission/completion and arbitration surfaces for TPC7 work dispatch.
- Risks: many indexed register banks must match exact queue counts in driver logic; mixing TPC, DMA, MME, and NIC QMAN conventions would be easy because layouts are similar; auto-generated offsets should be treated as hardware contract.
- Study notes: four PQs and five CQs are visible in the register layout; CP fence/barrier and LDMA support show that the QMAN does more than ring-buffer dispatch.

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi/gaudi.h`
- Purpose: small hand-written platform constants header for Gaudi memory map, BAR layout, engine counts, and basic device geometry.
- Important symbols/config: BAR IDs/sizes (`SRAM_BAR_ID`, `CFG_BAR_ID`, `HBM_BAR_ID`); physical/virtual base windows (`CFG_BASE`, `SRAM_BASE_ADDR`, `SPI_FLASH_BASE_ADDR`, scratchpad and firmware SRAM regions); host/DRAM physical ranges; `GAUDI_MSI_ENTRIES`; engine counts (`MME_NUMBER_OF_*`, `TPC_NUMBER_OF_ENGINES`, `DMA_NUMBER_OF_CHANNELS`, `NIC_NUMBER_OF_MACROS/ENGINES`, `NUMBER_OF_IF`); `QMAN_PQ_ENTRY_SIZE`, `DEVICE_CACHE_LINE_SIZE`, `MAX_ASID`.
- Dependencies: standalone constants; included broadly by Gaudi driver code.
- Integration role: central source for resource sizing, engine enumeration, and address-space assumptions used during init, MMU programming, queue sizing, and interrupt setup.
- Risks: these values are hardware-defining and not self-validating; mismatches propagate widely. `HOST_PHYS_SIZE` is unusually large and comments are essential to interpret it correctly.
- Study notes: counts line up with other headers in this subset, especially 8 TPCs and multi-engine NIC/QMAN/event tables.

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi/gaudi_async_events.h`
- Purpose: auto-generated enumeration of Gaudi asynchronous event IDs.
- Important symbols/config: `enum gaudi_async_event_id` starts at explicit hardware IDs and covers PCIe, TPC/MME/DMA/NIC SRAM/HBM ECC, MMU faults, decoder faults, PLLs, SEI, per-engine QMAN/core events, firmware/liveness/reset signals, and status events; terminates with `GAUDI_EVENT_SIZE`.
- Dependencies: none in-file; designed to pair with interrupt decoding and mapping tables.
- Integration role: provides stable symbolic names for firmware/hardware event numbers used in interrupt routing, logging, and fault handling.
- Risks: explicit numbering means insertions/reordering would silently break consumers; sparse numbering shows unused holes, so code must not assume compact ranges except via `GAUDI_EVENT_SIZE`.
- Study notes: event families are grouped by subsystem; QMAN events for all major engines appear late in the table, separate from ECC/decoder faults.

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi/gaudi_async_ids_map_extended.h`
- Purpose: auto-generated mapping table from fabric-controller event IDs to CPU-visible interrupt IDs plus validity/name metadata.
- Important symbols/config: `struct gaudi_async_events_ids_map { int fc_id; int cpu_id; int valid; char name[64]; }`; static `gaudi_irq_map_table[]` enumerates every `fc_id`, marking unused slots with `valid = 0` and empty names.
- Dependencies: relies only on basic C types; semantically tied to `gaudi_async_events.h`.
- Integration role: translation layer for interrupt/event presentation, likely used when decoding raw FC interrupt IDs into CPU interrupt groups and readable names.
- Risks: many different `fc_id` values intentionally collapse onto one `cpu_id` for grouped handling, so consumers must not assume 1:1 mapping; table is `static` in a header, which duplicates storage into each translation unit that includes it; any divergence from `gaudi_async_events.h` would be hard to notice.
- Study notes: grouped `cpu_id`s expose interrupt fan-in policy, e.g. all TPC SERR events map to one CPU interrupt, all SRAM SERR/DERR groups collapse similarly.

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi/gaudi_coresight.h`
- Purpose: hand-written enumerations indexing Gaudi CoreSight-related debug blocks.
- Important symbols/config: enum families for STM, ETF, funnel, BMON, and SPMU blocks, each defining a contiguous index space from `*_FIRST` to `*_LAST`; covers MME, DMA IF, CPU, DMA channels, PCIe, MMU, PSOC, NICs, and TPC EMLs.
- Dependencies: standalone; likely used with arrays of debug block descriptors/register bases elsewhere.
- Integration role: symbolic indexing for debug/trace/performance-monitor infrastructure rather than raw register access.
- Risks: ordering is the ABI for any parallel arrays; one visible oddity is `GAUDI_FUNNEL_SRAM_Y3_X4` appearing before `Y3_X3`, and `GAUDI_SPMU_MME2_MME2_ACC` has a duplicated token, both signs that consumers should treat names carefully and not infer ordering semantics beyond the enum values.
- Study notes: the number and grouping of debug endpoints mirrors the physical floorplan and interconnect topology more than software subsystem boundaries.

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi/gaudi_fw_if.h`
- Purpose: firmware-interface constants and small structs shared between Gaudi driver and firmware.
- Important symbols/config: MSI indices for event queue and selected NIC ports; firmware image offsets (`UBOOT_FW_OFFSET`, `LINUX_FW_OFFSET`); `HBM_TEMP_ADJUST_COEFF`; `enum gaudi_nic_axi_error`; `struct eq_nic_sei_event` packing AXI error cause and sub-ID into 64 bits; `struct gaudi_cold_rst_data` union exposing `spsram_init_done` plus raw little-endian word; `GAUDI_PLL_FREQ_LOW`.
- Dependencies: requires Linux integer types like `__u8`, `__le32`; no local includes shown, so includers must already provide those definitions.
- Integration role: shared ABI surface for event queue payloads, cold-reset scratch state, firmware placement, and selected interrupt semantics.
- Risks: layout-sensitive structs must remain firmware-compatible; endian-qualified members imply explicit wire/storage format; comments say `id` can be 0 or 1 for some causes, so generic consumers should not overgeneralize.
- Study notes: this file is small but ABI-relevant; any change would require coordinated firmware and host updates.

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi/gaudi_masks.h`
- Purpose: hand-written field/mask composition helpers and status predicates for Gaudi register programming.
- Important symbols/config: includes `asic_reg/gaudi_regs.h`; QMAN enable/protection/error macros for PCI DMA, HBM DMA, TPC, MME, NIC using `FIELD_PREP`; reset bit masks and shift definitions across low/high reset registers; CPU reset control masks; idle-check helpers `IS_QM_IDLE`, `IS_DMA_IDLE`, `IS_TPC_IDLE`, `IS_MME_IDLE`; `enum axi_id`; RAZWI initiator encoding macros and many precomputed initiator XY locations; miscellaneous masks for MMU capture, PCIe FLR, sync manager monitor fields, fence status, AXI/protection overrides.
- Dependencies: heavy dependency on generated register field macros from `gaudi_regs.h` plus kernel bit helpers like `BIT_MASK`, `GENMASK`, `FIELD_PREP`.
- Integration role: this is the driver’s convenience layer for constructing correct register values and interpreting state without open-coding bit math everywhere.
- Risks: these macros embed assumptions from specific engine instances (`DMA0_*`, `TPC0_*`, `MME0_*`, `NIC0_QM0_*`) and rely on layout uniformity across engines; misuse across non-uniform blocks would be subtle. Macro complexity also makes debugging expansions harder.
- Study notes: the file mixes three categories: value constructors, topology/reset description, and status-decoding helpers; the RAZWI encoding section is especially useful for tracing fault-origin IDs.

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi/gaudi_packets.h`
- Purpose: defines the command packet ABI submitted to Gaudi queue managers / command processors.
- Important symbols/config: packet ID extraction (`PACKET_HEADER_PACKET_ID_*`), `enum packet_id`, common control-field masks (`GAUDI_PKT_CTL_*`), and C layouts for each packet type: `packet_nop`, `packet_stop`, `packet_wreg32`, `packet_wreg_bulk`, `packet_msg_long`, `packet_msg_short`, `packet_msg_prot`, `packet_fence`, `packet_lin_dma`, `packet_arb_point`, `packet_repeat`, `packet_wait`, `packet_load_and_exe`, `packet_cp_dma`; multiple field masks for short message, fence, linear DMA, and load-and-execute variants.
- Dependencies: includes `<linux/types.h>` for little-endian integer types.
- Integration role: core binary interface between software command builders and hardware packet decoders; packet validation and queue submission code depend on these exact layouts.
- Risks: all structs are wire-format sensitive; flexible-array packets (`wreg_bulk`) require careful sizing/alignment; comments explicitly say the kernel validates headers before submission, so malformed `header` fields are a primary failure mode.
- Study notes: the ABI is compact and mostly header-plus-payload; `PACKET_MSG_SHORT` versus `PACKET_MSG_LONG/PROT` reflects different address/control paths, while `CP_DMA` and `LIN_DMA` expose two transfer mechanisms.

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi/gaudi_reg_map.h`
- Purpose: aliases selected PSOC scratchpad/cold-reset registers to semantic names.
- Important symbols/config: macros like `mmHW_STATE`, `mmGIC_*_POLL_REG`, boot status/error/version offsets, update status/command, `mmPREBOOT_PCIE_EN`, `mmCOLD_RST_DATA`, `mmUPD_PENDING_STS`, all mapped onto `mmPSOC_GLOBAL_CONF_*` registers.
- Dependencies: requires prior visibility of `mmPSOC_GLOBAL_CONF_*` register macros from another register header.
- Integration role: narrows a generic scratchpad register bank into a firmware/bootloader communication map used by host-side control paths.
- Risks: pure alias layer, so the semantic meaning exists only in names/comments; if underlying scratchpad allocation changes, all boot/update flows depending on these aliases break.
- Study notes: this is effectively a firmware mailbox map rather than a generic register map.

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/arc/gaudi2_arc_common_packets.h`
- Purpose: Gaudi2 ARC-side common constants for ARC CPU identities and ARC memory-region numbering.
- Important symbols/config: anonymous enum listing scheduler ARC IDs, per-subsystem QMAN ARC IDs (TPC/MME/EDMA/PDMA/ROT/NIC), special values `CPU_ID_ALL` and `CPU_ID_INVALID`, and maxima like `CPU_ID_MAX`; `enum arc_regions_t` maps region numbers 0..15 to SRAM/CFG/HBM/DCCM/PCIe/general/LBU address windows with comments describing required extension registers and ARC virtual base addresses.
- Dependencies: standalone.
- Integration role: shared naming for targeting firmware CPUs and programming ARC address translation/region selection.
- Risks: IDs are explicit and hardware-topology-specific; one entry is documented as “Never present”, so consumers must not assume all enum values are realizable devices.
- Study notes: comments are the main value here, because they explain how ARC virtual regions correspond to extension-register programming.

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/arc_farm_arc0_acp_eng_regs.h`
- Purpose: auto-generated register offsets for Gaudi2 `ARC_FARM_ARC0_ACP_ENG`, apparently an ACP arbitration/queue engine attached to ARC0.
- Important symbols/config: large banks of `ACP_PI_REG_[0..63]`, `ACP_CI_REG_[0..63]`, `ACP_PR_REG_[0..63]`, `ACP_MK_REG_[0..63]`, followed by selected queue/weight/debug registers such as `ACP_SELECTED_QUEUE_ID`, grant weights/counters, debug priority counters, and `ACP_DBG_REG`.
- Dependencies: standalone generated register-address header.
- Integration role: low-level programming surface for ARC0’s ACP engine, likely queue arbitration or packet scheduling associated with ARC-managed accelerators.
- Risks: names expose functionality but not field meaning; indexed banks imply software must know register semantics from companion masks/docs; since only addresses are present, accidental off-by-one indexing in higher layers would be hard to detect.
- Study notes: the repeated 64-entry banks strongly suggest per-queue state arrays; later registers look like arbitration instrumentation.

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/arc_farm_arc0_aux_masks.h`
- Purpose: auto-generated bitfield definitions for Gaudi2 `ARC_FARM_ARC0_AUX` registers.
- Important symbols/config: run/halt request/ack bits, reset-vector and debug-mode fields, ARC/cluster numbering, mapping-window fields for SRAM/PCIe/CFG/HBM/general regions, interrupt status/mask fields, ECC address/syndrome fields, CBU/LBU AXUSER/AXCACHE/LOCK/PROT override fields, DCCM queue control fields, LBW/CBU fork-window controls, ARC region config fields with ASID/MMU/protection bits, ordering-control fields, and miscellaneous scratch/debug counters.
- Dependencies: standalone masks header; pairs directly with `arc_farm_arc0_aux_regs.h`.
- Integration role: makes the ARC0 AUX register block usable by software without hard-coded bit constants, especially for boot, memory mapping, interrupt handling, queue plumbing, and bus attribute overrides.
- Risks: generated names are long and easy to misuse; several registers are repeated families (`CONTEXT_ID_n`, `ARC_REGION_CFG_n`) but masks are shared by suffix convention, so callers must pair them correctly. Typos like `TRMINATE` and `CASHE_RST_DISABLE` are part of the exposed identifier set.
- Study notes: this header is the semantic companion to the AUX register-address file; reading them together reveals the ARC control surface much more clearly than either alone.

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/arc_farm_arc0_aux_regs.h`
- Purpose: auto-generated register offsets for Gaudi2 `ARC_FARM_ARC0_AUX`.
- Important symbols/config: register map spans ARC run/halt/reset control, region base/offset programming for SRAM/PCIe/CFG/HBM/general windows, per-context IDs and CID offsets, software interrupt registers, SEI/REI status/mask/clear, ECC diagnostics, scratchpads and traffic counters, CBU/LBU override/credit/attribute controls, DCCM queue state for eight queues, LBW/CBU fork windows, ARC region config array `[0..15]`, DCCM termination/security knobs, and AXI ordering controls.
- Dependencies: standalone address file; semantically paired with `arc_farm_arc0_aux_masks.h`.
- Integration role: main MMIO surface for controlling and observing an ARC scheduler/QMAN auxiliary block on Gaudi2.
- Risks: broad control scope means this block affects boot, memory translation, interrupts, and queueing; wrong programming could brick an ARC core or misroute traffic. Consumers must use matching masks because names alone do not encode width/placement.
- Study notes: address layout is grouped by function, not strictly by software use case: control at `0x4E881xx`, interrupts/ECC around `0x4E882xx`, counters/overrides in `0x4E883xx-0x4E884xx`, queue state in `0x4E885xx`, and region/fork/ordering logic later.

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/arc_farm_arc0_dup_eng_axuser_regs.h`
- Purpose: auto-generated register offsets for an `AXUSER` block associated with `ARC_FARM_ARC0_DUP_ENG`.
- Important symbols/config: HB-side user fields (`HB_ASID`, `HB_MMU_BP`, `HB_STRONG_ORDER`, `HB_NO_SNOOP`, `HB_WR_REDUCTION`, `HB_RD_ATOMIC`, `HB_QOS`, `HB_RSVD`, `HB_EMEM_CPAGE`, `HB_CORE`), end-to-end coordinate, HB read/write override low/high registers, and LB-side coordinate/lock/reserved/override registers.
- Dependencies: standalone generated register-address header.
- Integration role: exposes programmable AXI user/attribute metadata for a duplicated ARC engine path, likely for MMU contexting, coherency, QoS, and routing identity.
- Risks: AXUSER programming is fabric-visible and security-sensitive; wrong ASID/MMU/protection-related values can cause isolation or translation bugs. No masks are present here, so companion mask/docs are required for safe use.
- Study notes: the split between HB and LB registers suggests separate high-bandwidth and local-bus attribute channels, with override registers intended for force-programming transactions.
