## `sources/bpf-next/drivers/net/ethernet/huawei/hinic/hinic_hw_qp_ctxt.h`
- Purpose: defines wire-format queue-pair context layouts for HiNIC send/receive queues and the bitfield packing macros used to program them through the command queue path.
- Important symbols: `struct hinic_qp_ctxt_header`, `struct hinic_sq_ctxt`, `struct hinic_rq_ctxt`, plus `HINIC_*_SET` macros for CEQ attributes, producer/consumer indices, page PFNs, prefetch cache tuning, and block PFNs. `HINIC_Q_CTXT_MAX` ties maximum batched contexts to `HINIC_CMDQ_BUF_SIZE`, so command queue buffer sizing constrains queue context programming.
- Dependencies: uses Linux integer types and `hinic_hw_cmdq.h` for command-buffer sizing. The structs are clearly ABI-facing: fixed-width fields, reserved slots, and explicit PFN shifts imply direct firmware/HW consumption.
- Integration role: this header is the contract between queue management code and firmware when creating/updating SQ/RQ state. The `*_SIZE()` helpers suggest callers build command payloads containing one header plus variable numbers of contexts.
- Risks: heavy macro duplication for SQ/RQ fields makes copy/paste bugs easy; no compile-time packing/asserts are present; PFN shifts (`12` for page, `9` for block) are hardware assumptions that must stay aligned with allocator/page-size code.
- Study notes: map each context field to the queue allocator in `hinic_hw_wq.c` and to any code that sends `hinic_sq_ctxt_block`/`hinic_rq_ctxt_block` through CMDQ.

## `sources/bpf-next/drivers/net/ethernet/huawei/hinic/hinic_hw_wq.c`
- Purpose: implements low-level work-queue storage management, including DMA-backed queue pages, queue-set block allocation, command-queue-special allocation, and generic WQE read/write helpers with wraparound handling.
- Important symbols: `hinic_wqs_alloc/free`, `hinic_wq_allocate/free`, `hinic_wqs_cmdq_alloc/free`, `hinic_get_wqe`, `hinic_return_wqe`, `hinic_put_wqe`, `hinic_read_wqe`, `hinic_write_wqe`. The queue geometry helpers `WQE_PAGE_OFF`, `WQE_PAGE_NUM`, `MASKED_WQE_IDX`, and the shadow-copy path are central.
- Dependencies: relies on `struct hinic_hwif`/PCI DMA APIs, atomic indices, semaphores, and `hinic_hw_wqe.h`/`hinic_hw_cmdq.h`. Endianness matters for page address tables: hardware page pointers are stored big-endian via `cpu_to_be64`.
- Integration role: this is the storage substrate used by higher-level SQ/RQ/CMDQ code. Queue consumers/producers reserve WQEBBs here, while queue-page physical addresses feed the context structures from `hinic_hw_qp_ctxt.h`.
- Risks: queue-set free block management is a bounded ring over `WQS_MAX_NUM_BLOCKS`; correctness depends on caller discipline and semaphore protection rather than richer invariants. Shadow WQE handling for page-crossing WQEs is subtle; any mismatch between `max_wqe_size`, page indexing, and copy-back timing can corrupt descriptors. Cleanup paths are careful but asymmetric between `devm_*`, coherent DMA, and `vzalloc`, so lifetime bugs would be hard to debug.
- Study notes: read alongside callers in SQ/RQ code to see when `hinic_write_wqe` is required; page-crossing WQEs are returned as shadow buffers and only copied back on write.

## `sources/bpf-next/drivers/net/ethernet/huawei/hinic/hinic_hw_wq.h`
- Purpose: declares the core queue storage structs and exported APIs for queue-set allocation and generic WQE access.
- Important symbols: `struct hinic_wq` tracks queue geometry, page/block placement, shadow buffers, and atomic producer/consumer accounting. `struct hinic_wqs` represents a pool of DMA pages subdivided into fixed blocks; `struct hinic_cmdq_pages` is the command-queue-specific variant.
- Dependencies: includes `hinic_hw_if.h` for hardware interface ownership and `hinic_hw_wqe.h` for the generic `struct hinic_hw_wqe` union returned by accessors.
- Integration role: this header is shared by SQ/RQ/CMDQ layers, giving them a common allocator and cursor model instead of queue-specific storage code.
- Risks: the API exposes raw indices and pointers, so misuse is easy. `block_vaddr` is typed as `u64 *` because it stores hardware-visible 64-bit addresses, which is easy to confuse with actual queue memory.
- Study notes: `delta` is the free-space/used-space counter that drives both producer and consumer fast paths; understanding its invariant is key to reading TX/RX code.

## `sources/bpf-next/drivers/net/ethernet/huawei/hinic/hinic_hw_wqe.h`
- Purpose: defines the on-wire/on-device layout of command, send, and receive WQEs/CQEs plus all related bitfield macros and protocol enums.
- Important symbols: command queue control/header macros (`HINIC_CMDQ_CTRL_*`, `HINIC_CMDQ_WQE_HEADER_*`), SQ task/control macros (`HINIC_SQ_CTRL_*`, `HINIC_SQ_TASK_INFO*_*`), RQ completion parsing macros (`HINIC_RQ_CQE_STATUS_*`, VLAN/RSS helpers), and the descriptor structs `hinic_cmdq_wqe`, `hinic_sq_wqe`, `hinic_rq_wqe`, `hinic_hw_wqe`.
- Dependencies: depends on `hinic_common.h` for shared SGE definitions. This file is the ABI bridge between software packet/command preparation and hardware parsing.
- Integration role: TX/RX paths fill and decode these structures directly, and low-level queue code treats them as opaque payloads. Size helpers like `HINIC_SQ_WQE_SIZE(nr_sges)` and constants like `HINIC_SQ_WQE_MAX_SIZE` drive allocator sizing and shadow-buffer sizing.
- Risks: bitfield programming is entirely macro-based, so bad shifts or mismatched endianness would silently produce malformed descriptors. There are no static assertions for struct sizes/alignment despite hardware-format comments.
- Study notes: pair each macro family with its use site in `hinic_tx.c`, `hinic_rx.c`, and command queue code; this file is mostly meaningful when traced from those callers.

## `sources/bpf-next/drivers/net/ethernet/huawei/hinic/hinic_main.c`
- Purpose: top-level netdev/PCI driver entry point for legacy HiNIC, covering probe/remove, interface open/close, queue object creation, feature toggles, RSS setup, link-event callbacks, and netdevice ops registration.
- Important symbols: module params `tx_weight`/`rx_weight`, PCI IDs, `hinic_open`, `hinic_close`, `create_txqs/rxqs`, `hinic_enable_rss`, `set_features`, `nic_dev_init`, `hinic_probe/remove`, and the PF/VF-specific `net_device_ops` tables.
- Dependencies: ties together almost every subsystem visible here: hardware device init, port management, TX/RX queue wrappers, debugfs, devlink, SR-IOV, RSS, and firmware callbacks. Uses `mgmt_lock` semaphore to serialize management operations and state changes.
- Integration role: orchestrates lifecycle. `hinic_hwdev_ifup()` allocates hardware queue resources, `create_txqs/rxqs()` build logical wrappers, feature programming pushes configuration to firmware, and link events update carrier and VF notifications.
- Risks: cleanup paths are long and order-sensitive; correct unwinding depends on flags like `HINIC_INTF_UP` and `HINIC_RSS_ENABLE`. `change_mac_addr` iterates VLAN bitmap and stops on first failure, so partial programming across VLANs is possible. RSS enablement degrades to single-queue mode on template allocation failure.
- Study notes: read `hinic_open` and `nic_dev_init` first for lifecycle, then `set_features` for runtime configuration policy. Feature failure handling mutates `netdev->features` directly on partial errors.

## `sources/bpf-next/drivers/net/ethernet/huawei/hinic/hinic_port.c`
- Purpose: wraps firmware/management commands for link, MAC, VLAN, MTU, RSS, offloads, pause/PFC, statistics, LEDs, SFP access, and related port-level controls.
- Important symbols: `change_mac`, `hinic_port_*` helpers, RSS helpers (`hinic_rss_set_indir_tbl`, `hinic_set_rss_type`, `hinic_rss_template_alloc/free`, etc.), offload setters (`hinic_set_rx_csum_offload`, `hinic_set_rx_lro_state`, `hinic_set_vlan_fliter`), and telemetry/accessors like `hinic_get_vport_stats` and `hinic_get_sfp_eeprom`.
- Dependencies: depends on management message transport (`hinic_port_msg_cmd`, `hinic_hilink_msg_cmd`, `hinic_cmdq_direct_resp`, `hinic_msg_to_mgmt`) and on the command/request structs from `hinic_port.h`. RSS indirect/context programming mixes port mailbox commands and direct command-queue programming.
- Integration role: this is the policy-to-firmware boundary used by `hinic_main.c`, SR-IOV control, and ethtool-like functionality. It centralizes function-id stamping and response validation.
- Risks: behavior varies by PF/VF and firmware support; some paths translate unsupported responses into success-like fallbacks, others return hard errors. The RSS indirect-table writer does explicit endian munging in-place and pushes the table in two halves, which is easy to break if structure layout changes.
- Study notes: this file is mostly request marshalling. Track which calls use CMDQ versus mailbox because that reveals which operations are performance/format sensitive.

## `sources/bpf-next/drivers/net/ethernet/huawei/hinic/hinic_port.h`
- Purpose: declares the firmware command/response payloads, enums, statistics layouts, and public port-control API used by the driver.
- Important symbols: control enums for RX mode, link/port state, speed, link mode, TSO, LEDs; RSS constants `HINIC_RSS_KEY_SIZE`/`HINIC_RSS_INDIR_SIZE`; huge stats structs (`hinic_vport_stats`, `hinic_phy_port_stats`); and all firmware payload structs like `hinic_port_mac_cmd`, `hinic_rss_context_table`, `hinic_pause_config`.
- Dependencies: includes `hinic_dev.h`, so it is part of the main NIC control surface rather than a standalone firmware header.
- Integration role: provides the exact ABI layouts consumed by `hinic_port.c`, `hinic_sriov.c`, and management callback code. Reserved fields and fixed-width types indicate direct firmware compatibility requirements.
- Risks: duplicated `STD_SFP_INFO_MAX_SIZE` define appears twice. Structs are large and numerous with minimal comments, so version drift against firmware is a real risk.
- Study notes: use this as a reference map while reading `hinic_port.c`; most functions there are straightforward fill/send/validate wrappers over these structs.

## `sources/bpf-next/drivers/net/ethernet/huawei/hinic/hinic_rx.c`
- Purpose: implements RX queue runtime logic: skb allocation/mapping, refill, IRQ/NAPI handling, CQE parsing, checksum/VLAN/LRO handling, jumbo receive assembly, and per-queue statistics.
- Important symbols: `rx_alloc_pkts`, `rxq_recv`, `rx_irq`, `rx_poll`, `hinic_init_rxq`, `hinic_clean_rxq`, plus helpers `rx_csum`, `rx_recv_jumbo_pkt`, `free_all_rx_skbs`. Constants such as `HINIC_RX_BUFFER_WRITE` and `LRO_REPLENISH_THLD` tune refill behavior.
- Dependencies: relies on higher-level RQ helpers from `hinic_hw_qp.h`, generic WQ accessors, WQE/CQE layouts from `hinic_hw_wqe.h`, Linux NAPI/IRQ/DMA APIs, and netdevice GRO/VLAN helpers.
- Integration role: bridges hardware receive queues to Linux networking. It replenishes RQ WQEs with DMA-mapped skbs, turns CQEs into skbs, updates stats, and re-arms MSI-X through hardware helpers.
- Risks: refill and completion handling assume strict ordering barriers (`dma_rmb`, `wmb`) around CQE status and WQE publication. `rxq_stats.alloc_skb_err` exists in the header but is not updated here. Jumbo-packet assembly chains skbs via `frag_list`/`next`, which is correct but fragile if buffer accounting changes.
- Study notes: the receive loop depends on `hinic_rq_*` helpers not shown here; treat `ci`, `saved_skb`, and `cqe[ci]` as the critical queue-index linkage.

## `sources/bpf-next/drivers/net/ethernet/huawei/hinic/hinic_rx.h`
- Purpose: declares the logical RX queue wrapper, stats structure, and exported init/cleanup/stats APIs.
- Important symbols: checksum status masks `HINIC_RX_CSUM_OFFLOAD_EN`, `HINIC_RX_CSUM_HW_CHECK_NONE`, `HINIC_RX_CSUM_IPSU_OTHER_ERR`; `struct hinic_rxq_stats`; `struct hinic_rxq`.
- Dependencies: depends on `hinic_hw_qp.h` for the hardware RQ object and Linux NAPI/u64-stats infrastructure.
- Integration role: this is the interface used by `hinic_main.c` to create per-queue RX wrappers and by stats aggregation code to read queue counters safely.
- Risks: `alloc_skb_err` is defined but unused in the visible implementation, suggesting either dead accounting or missing instrumentation.
- Study notes: the queue object is intentionally thin; most behavior lives in `hinic_rx.c` and in the unseen hardware RQ helpers.

## `sources/bpf-next/drivers/net/ethernet/huawei/hinic/hinic_sriov.c`
- Purpose: implements PF/VF SR-IOV control, VF mailbox command handling, VF state tracking, ndo VF operations, and SR-IOV enable/disable sequencing.
- Important symbols: module param `set_vf_link_state`, VF state mutators (`hinic_set_vf_mac`, `hinic_set_vf_vlan`, `hinic_set_vf_tx_rate`, `hinic_set_vf_spoofchk`, `hinic_set_vf_link_state`), PF mailbox handlers (`nic_pf_mbox_handler`, `cfg_mbx_pf_proc_vf_msg`), and `hinic_pci_sriov_enable/disable/configure`.
- Dependencies: depends on hardware mailbox/CMDQ infrastructure, port-control wrappers, VF bookkeeping in `struct vf_data_storage`, and PCI SR-IOV APIs. It also interacts with queue-page-size setup via `hinic_set_wq_page_size`.
- Integration role: this is the PF control plane for VFs. It persists PF-enforced policy in `vf_infos`, replays it on VF registration, forwards supported VF mailbox commands to firmware, and exposes Linux ndo hooks for admin operations.
- Risks: state is split between firmware and cached `vf_infos`; replay after VF register must stay consistent. Several operations treat firmware “unsupported” specially, producing mixed semantic returns. Removal/disable flows rely on state bits (`HINIC_SRIOV_ENABLE`, `HINIC_SRIOV_DISABLE`, `HINIC_FUNC_REMOVE`) and timing sleeps rather than stronger synchronization.
- Study notes: separate three concerns while reading: PF-admin ndo handlers, VF mailbox emulation/forwarding, and SR-IOV lifecycle. The VF ID mapping macros matter because hardware numbering starts at 1.

## `sources/bpf-next/drivers/net/ethernet/huawei/hinic/hinic_sriov.h`
- Purpose: declares SR-IOV state types, VF bookkeeping structs, VF-related firmware payloads, and exported ndo/lifecycle APIs.
- Important symbols: `OS_VF_ID_TO_HW`, `HW_VF_ID_TO_OS`, `enum hinic_sriov_state`, `struct hinic_sriov_info`, `struct vf_data_storage`, `struct hinic_port_mac_update`, `struct hinic_vf_vlan_config`.
- Dependencies: includes `hinic_hw_dev.h`, and uses kernel netdevice/PF-VF concepts indirectly through function prototypes.
- Integration role: shared contract between `hinic_main.c` and `hinic_sriov.c` for VF administration and removal coordination.
- Risks: `state` is an `unsigned long` bitmap with only enum indices for documentation; callers must use bitops consistently. `vf_data_storage` mixes policy, runtime registration, and hardware-programmed state in one struct.
- Study notes: use this header to decode the meaning of `vf_infos` fields when reading mailbox handlers and ndo VF operations.

## `sources/bpf-next/drivers/net/ethernet/huawei/hinic/hinic_tx.c`
- Purpose: implements TX queue runtime logic: skb DMA mapping, offload descriptor programming, queue submission, completion polling via NAPI, and per-queue stats.
- Important symbols: `hinic_xmit_frame`, `hinic_lb_xmit_frame`, `tx_map_skb`, `hinic_tx_offload`, `offload_tso`, `offload_csum`, `free_tx_poll`, `hinic_init_txq`, `hinic_clean_txq`. The offload helpers encode hardware task/control fields using macros from `hinic_hw_wqe.h`.
- Dependencies: relies on SQ helpers from `hinic_hw_qp.h`, generic WQ accessors, Linux DMA/NAPI/netdev APIs, and protocol headers for IPv4/IPv6/TCP/UDP/SCTP parsing.
- Integration role: bridges Linux skb semantics to hardware send WQEs. It maps skb fragments into SGEs, programs TSO/checksum/VLAN offload metadata, rings doorbells, and reclaims completed skbs from hardware consumer index progress.
- Risks: offload programming is complex for encapsulation, extension headers, and SCTP; unsupported tunnel cases fall back to software checksum help. Queue-stop/wake logic depends on accurate free-WQEBB accounting and races are explicitly handled with a retry after `netif_stop_subqueue`. The code tolerates more than 17 frags only as a stat increment before rejecting if `nr_sges > max_sges`.
- Study notes: follow the submission path in order: pad/map -> reserve WQE -> fill SGEs -> encode offload task -> write WQE -> possibly ring DB. For completion, `hinic_sq_read_wqebb` is used first to learn variable WQE size.

## `sources/bpf-next/drivers/net/ethernet/huawei/hinic/hinic_tx.h`
- Purpose: declares the logical TX queue wrapper, stats structure, and exported TX runtime/init APIs.
- Important symbols: `struct hinic_txq_stats`, `struct hinic_txq`, `hinic_xmit_frame`, `hinic_lb_xmit_frame`, `hinic_init_txq`, `hinic_clean_txq`.
- Dependencies: includes `hinic_common.h` for SGE type and `hinic_hw_qp.h` for the hardware SQ object.
- Integration role: used by `hinic_main.c` to allocate logical TX queues and by stats aggregation to read queue counters.
- Risks: queue object exposes raw SGE arrays used for both map and free paths; correctness depends on keeping `max_sges` aligned with hardware limits.
- Study notes: this header is intentionally minimal; the real semantics are in `hinic_tx.c`.

## `sources/bpf-next/drivers/net/ethernet/huawei/hinic3/Kconfig`
- Purpose: build-time configuration entry for the newer `hinic3` driver.
- Important symbols/configuration: `config HINIC3` is a tristate, depends on little-endian CPUs, `X86 || ARM64 || COMPILE_TEST`, `PCI_MSI`, and `64BIT`, and selects `AUXILIARY_BUS`, `DIMLIB`, and `PAGE_POOL`.
- Dependencies: the explicit `!CPU_BIG_ENDIAN` dependency is important because the comment says HW/management structures are little-endian and not yet converted.
- Integration role: gates compilation of the full `hinic3` object list and documents the platform assumptions for the 3rd-gen driver.
- Risks: portability is intentionally restricted; endian handling is incomplete by design, so any future arch expansion needs real byte-order work.
- Study notes: compare this with the legacy `hinic` code paths: `hinic3` is clearly a distinct driver, not an incremental patch on the old one.

## `sources/bpf-next/drivers/net/ethernet/huawei/hinic3/Makefile`
- Purpose: defines the single composite kernel module build for `hinic3`.
- Important symbols/configuration: `obj-$(CONFIG_HINIC3) += hinic3.o` and the `hinic3-objs` list enumerate command queue, HW interface/device, IRQ, netdev ops, RSS, RX/TX, and work queue implementation units.
- Dependencies: the object list shows broad subsystem separation and confirms `hinic3_cmdq.o`, `hinic3_wq.o`, `hinic3_rx.o`, and `hinic3_tx.o` are independent compilation units.
- Integration role: build glue only, but useful for locating subsystem boundaries and for understanding link order of the driver.
- Risks: none in logic, but the object list is the authoritative manifest for what constitutes the driver; stale entries would cause silent feature loss or link failures.
- Study notes: use this file as the roadmap when expanding research beyond the subset.

## `sources/bpf-next/drivers/net/ethernet/huawei/hinic3/hinic3_cmdq.c`
- Purpose: implements the 3rd-generation driver’s command queue subsystem, including DMA-backed command buffers, WQE construction, synchronous command submission, CEQ-driven completion handling, queue context programming, reinit, and teardown.
- Important symbols: `hinic3_alloc_cmd_buf/free_cmd_buf`, `hinic3_cmdq_direct_resp`, `hinic3_cmdq_detail_resp`, `hinic3_cmdq_ceq_handler`, `hinic3_cmdqs_init/free`, `hinic3_reinit_cmdq_ctxts`, and many local helpers around WQE/control/header encoding. `cmd_infos[]` is the key software shadow tying queue slots to completions, buffers, and timeout handling.
- Dependencies: uses `hinic3_wq`, CEQ handling, HWDB allocation, management mailbox transport, DMA pool allocation, completion primitives, and Linux `FIELD_PREP/GET`. Unlike legacy `hinic`, the visible format is little-endian, with explicit comments about hardware byte swapping.
- Integration role: this is the main control-plane transport for hinic3. Callers prepare `hinic3_cmd_buf` payloads, submit to the sync CMDQ, and optionally receive direct or buffer responses while CEQ completions advance the queue.
- Risks: timeout handling is deliberately complex, with distinctions among real timeout, fake timeout, and force-stop to avoid use-after-free of command buffers. Queue enable/disable state is global in `cmdqs`, so device removal/reset paths must stop new submissions before flushing. Command queue context setup depends on whether the WQ uses 0-level or 1-level CLA, which changes PFN programming and block allocation.
- Study notes: read the synchronous path in this order: `hinic3_cmdq_direct_resp/detail_resp` -> `cmdq_sync_cmd_exec` -> `cmdq_set_lcmd_wqe` -> CEQ handler/completion path. The comments around `hinic3_cmdq_buf_swab32` in `hinic3_common.c` explain part of the ABI model.

## `sources/bpf-next/drivers/net/ethernet/huawei/hinic3/hinic3_cmdq.h`
- Purpose: declares the hinic3 CMDQ wire structures, queue/container types, command buffer objects, and public APIs.
- Important symbols: `CMDQ_DEPTH`, `struct cmdq_wqe` with `static_assert(sizeof(struct cmdq_wqe) == 64)`, `enum hinic3_cmdq_type`, `enum hinic3_cmdq_cmd_type`, `struct hinic3_cmd_buf`, `struct hinic3_cmdq_cmd_info`, `struct hinic3_cmdq`, and `struct hinic3_cmdqs`.
- Dependencies: includes `hinic3_hw_intf.h` and `hinic3_wq.h`, so it sits at the intersection of hardware interface and generic queue memory.
- Integration role: defines both the hardware descriptor layout and the software bookkeeping needed to correlate queue slots with pending synchronous commands.
- Risks: `cmd_info` stores raw pointers to stack-managed completion/error/direct-response storage from submitters, so lifetime is only safe because submission is synchronous and protected by flush/timeout logic.
- Study notes: the header makes clear that all CMDQ WQEs are fixed 64-byte units in hinic3, unlike the more varied legacy descriptor ecosystem.

## `sources/bpf-next/drivers/net/ethernet/huawei/hinic3/hinic3_common.c`
- Purpose: provides small shared helpers for aligned coherent DMA allocation, timeout polling, and cmdq buffer dword swapping.
- Important symbols: `hinic3_dma_zalloc_coherent_align`, `hinic3_dma_free_coherent_align`, `hinic3_wait_for_timeout`, `hinic3_cmdq_buf_swab32`.
- Dependencies: uses DMA APIs and `read_poll_timeout`. The swab helper reflects a hardware/software endianness quirk described in the comment.
- Integration role: utility layer for subsystems that need alignment-sensitive DMA buffers or generic wait loops; the cmdq swab helper is especially relevant to management/control-plane payload handling.
- Risks: the aligned DMA allocator may allocate a larger second buffer after freeing the first when alignment is not met; callers must always free via the paired helper using `real_size` and original addresses.
- Study notes: the comment above `hinic3_cmdq_buf_swab32` is an important ABI note for any future management-structure work.

## `sources/bpf-next/drivers/net/ethernet/huawei/hinic3/hinic3_common.h`
- Purpose: declares shared minimal common types and helpers for hinic3.
- Important symbols: `HINIC3_MIN_PAGE_SIZE`, `struct hinic3_dma_addr_align`, `enum hinic3_wait_return`, `struct hinic3_sge`, and inline `hinic3_set_sge`.
- Dependencies: only needs `<linux/device.h>`, which keeps it broadly reusable across hinic3 subsystems.
- Integration role: this is the low-level common vocabulary for DMA-aligned memory and simple SGEs used by command queues and likely data queues elsewhere in the driver.
- Risks: `hinic3_set_sge` takes `__le32 len`, so callers must supply already-endian-correct lengths; that is easy to miss if mixing host-endian integers and preformatted command structures.
- Study notes: this header is small but foundational. The SGE format and wait-state enum show the style of hinic3’s hardware contract: explicit endian types and polled completion helpers.
