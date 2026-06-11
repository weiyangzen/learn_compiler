## `sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/nic/otx2_struct.h`
- Purpose: hardware-facing NIX descriptor/completion ABI for OcteonTX2/CN10K NIC TX/RX paths.
- Important symbols: `enum nix_*` families define CQE/SQE sizes, checksum types, subdescriptor kinds, send-memory algorithms, queue interrupt/status codes; `struct nix_cqe_rx_s`, `nix_cqe_tx_s`, `nix_sqe_hdr_s`, `nix_sqe_ext_s`, `nix_sqe_sg_s`, `nix_sqe_mem_s` are the core wire layouts.
- Dependencies: relies on kernel fixed-width types and `BIT_ULL`; consumed directly by TX/RX, XDP/XSK, QoS, and PTP code.
- Integration role: this header is the common contract between driver software and NIX hardware/FW mailboxes; `otx2_txrx.c` builds SQEs from these layouts and parses CQEs back.
- Risks: C bitfield layout is compiler/endianness sensitive; correctness assumes the kernel/toolchain ABI matches hardware expectations. Reserved fields and descriptor size comments matter because later code walks descriptors by size rather than by higher-level objects.
- Study notes: trace the RX path through `nix_rx_parse_s` and `nix_rx_sg_s`, then the TX path through `nix_sqe_hdr_s` + `EXT`/`SG`/`MEM` subdescriptors.

## `sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/nic/otx2_tc.c`
- Purpose: TC offload implementation for flower filters, ingress/egress `matchall`, policing, mirroring/multicast, queue steering, marks, and HTB handoff.
- Important symbols: `otx2_get_txschq_rate_regval()` encodes scheduler rate/burst registers; `otx2_tc_prepare_flow()` translates Linux flow dissector keys into `npc_install_flow_req`; `otx2_tc_parse_actions()` maps TC actions to NIX/NPC actions; `otx2_tc_update_mcam_table_*()` maintain ordered MCAM priorities.
- Dependencies: Linux TC/flow APIs, mailbox helpers, CN10K policer helpers, QoS helpers, and many device capability flags (`OTX2_FLAG_*`, `is_cn20k()`, `is_dev_otx2()`).
- Integration role: it is the main control-plane bridge from `ndo_setup_tc` into NPC MCAM programming and scheduler/policer configuration.
- Risks: many feature combinations are explicitly unsupported; behavior depends heavily on platform generation. The mark flag cleanup in `otx2_tc_del_flow()` looks suspicious because `OTX2_FLAG_TC_MARK_ENABLED` is cleared when `refcount_dec_and_test()` is false, which is the opposite of the “last user removed” case.
- Study notes: follow add/delete lifecycle via `otx2_tc_add_flow()` and `otx2_tc_del_flow()`; the CN20K paths diverge early and should be read separately from legacy MCAM reshuffling.

## `sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/nic/otx2_txrx.c`
- Purpose: hot-path packet TX/RX, NAPI polling, CQE parsing, SQE building, checksum/TSO/PTP handling, XDP/XSK transmit, and queue cleanup.
- Important symbols: `otx2_napi_handler()` multiplexes RX/TX CQ polling; `otx2_rcv_pkt_handler()` and `otx2_xdp_rcv_pkt_handler()` split normal SKB vs XDP receive; `otx2_sq_append_skb()` is the main TX entry; `otx2_sqe_add_*()` populate hardware subdescriptors.
- Dependencies: `otx2_struct.h` ABI, hardware ops in `pfvf->hw_ops`, DMA mapping helpers, Linux SKB/XDP/PTP APIs, optional CN10K IPsec static key, and XSK helpers from `otx2_xsk.c`.
- Integration role: this is the data plane shared by VF/PF/representor modes; higher-level drivers just choose queues and call into it.
- Risks: complex ownership rules around DMA mappings, page pools, XDP redirect, and TSO segmentation. Several paths mutate packet headers in place for offload setup; failures after partial setup must unwind correctly. RX error handling intentionally forwards some parser errors, so userspace-visible behavior depends on feature flags like `RXALL`.
- Study notes: read in order: CQ polling, RX fragment assembly, TX SQE construction, then cleanup paths. `otx2_set_txtstamp()` is the dense one-step PTP corner case.

## `sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/nic/otx2_txrx.h`
- Purpose: shared TX/RX constants, queue structs, and function prototypes for the OcteonTX2 NIX datapath.
- Important symbols: `struct otx2_snd_queue`, `otx2_cq_queue`, `otx2_pool`, `otx2_qset`, `sg_list`; sizing macros such as `RCV_FRAG_LEN()`, `OTX2_MAX_FRAGS_IN_SQE`, `MAX_XDP_MTU`; `otx2_iova_to_phys()` for optional IOMMU translation.
- Dependencies: kernel networking, IOMMU, VLAN, and XDP socket headers.
- Integration role: defines the in-memory queue state consumed by `otx2_txrx.c`, QoS SQ setup, representor NAPI setup, and XSK zero-copy handling.
- Risks: queue structs are cacheline aligned and hot-path sensitive; any field ordering changes can affect performance and assumptions elsewhere. `OTX2_MAX_FRAGS_IN_SQE` bounds scatter-gather handling across multiple modules.
- Study notes: map the queue fields to their users in `otx2_txrx.c` before changing any layout.

## `sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/nic/otx2_vf.c`
- Purpose: PCI VF driver entrypoint, mailbox interrupt/work handling, device probe/remove, netdevice ops, and feature wiring for the virtual-function NIC.
- Important symbols: `otx2vf_vfaf_mbox_*()` handle PF/AF mailbox down/up channels; `otx2vf_probe()` performs resource attach, IRQ setup, PTP/IPsec/TC/devlink init; `otx2vf_xmit()` is the VF TX ndo that hands packets to `otx2_sq_append_skb()`.
- Dependencies: common OTX2 helpers, PTP, CN10K/IPsec support, PCI/MSI-X, Linux netdev ops.
- Integration role: binds the generic OcteonTX2 control/data path into a VF-specific PCI driver with mailbox-based management.
- Risks: probe has a long staged init path with many rollback labels; ordering mistakes here can leak interrupts/workqueues/resources. Mailbox handling trusts message IDs/signatures and multiplexes both response and notification channels.
- Study notes: use `otx2vf_probe()` as the top-level map of subsystem dependencies; it shows when TC, QoS, devlink, PTP, IPsec, and AF_XDP become available.

## `sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/nic/otx2_xsk.c`
- Purpose: AF_XDP zero-copy pool lifecycle, XSK wakeups, RX buffer sourcing from XSK pools, and zero-copy TX submission.
- Important symbols: `otx2_xsk_pool_enable()/disable()/setup()`, `otx2_xsk_pool_alloc_buf()`, `otx2_xsk_wakeup()`, `otx2_zc_napi_handler()`, and the internal `otx2_clean_up_rq()`.
- Dependencies: XDP socket driver APIs, mailbox AQ disable operations, RX/TX cleanup helpers from the main datapath.
- Integration role: plugs AF_XDP buffers into queue provisioning and replaces normal refill/RSS behavior for selected queue IDs.
- Risks: queue reconfiguration is destructive to existing RX state and depends on `otx2_clean_up_rq()` fully draining buffers. `otx2_xsk_ctx_disable()` writes RQ/aura/pool state directly; failure sequencing matters.
- Study notes: track queue ID translation carefully: RX queue `qidx` maps to TX SQ `qidx + hw.tx_queues` for XSK TX.

## `sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/nic/otx2_xsk.h`
- Purpose: minimal AF_XDP/XSK interface declarations for the OTX2 driver.
- Important symbols: pool setup/enable/disable, wakeup, RX buffer allocation, zero-copy NAPI submission, and SQ attachment APIs.
- Dependencies: forward declarations for `otx2_nic`, `xsk_buff_pool`, `net_device`, and TX queue structs.
- Integration role: lets common datapath and queue setup code call XSK support without depending on the implementation file.
- Risks: none in isolation; all semantics live in `otx2_xsk.c`.
- Study notes: use as the public surface for AF_XDP support in this driver subset.

## `sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/nic/qos.c`
- Purpose: HTB/QoS software tree management and translation of class hierarchy into NIX transmit scheduler queue topology and shaping configuration.
- Important symbols: `struct otx2_qos_node` is manipulated here via helpers such as `otx2_qos_alloc_root()`, `otx2_qos_sw_create_leaf_node()`, `otx2_qos_txschq_alloc()`, `otx2_qos_txschq_push_cfg()`, and public `otx2_setup_tc_htb()`.
- Dependencies: mailbox `nix_txsch_*` messages, rate encoding from `otx2_get_txschq_rate_regval()`, queue enable/disable helpers in `qos_sq.c`, and Linux TC HTB offload API.
- Integration role: implements the TC HTB control plane used by `otx2_setup_tc()`, managing both software class tree state and hardware scheduler resource allocation.
- Risks: many rollback paths attempt to restore prior scheduler state; partial failures can desynchronize software tree, SQ mapping, and hardware scheduler allocation. The `force` parameter of `otx2_qos_leaf_del_last()` is unused in visible code.
- Study notes: understand the three representations separately: software tree, allocated `otx2_qos_cfg` scheduler resources, and live hardware programming.

## `sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/nic/qos.h`
- Purpose: QoS/HTB public definitions, limits, queue-map state, and API prototypes.
- Important symbols: `OTX2_QOS_MAX_LEAF_NODES`, `struct otx2_qos_cfg`, `struct otx2_qos`, `struct otx2_qos_node`, and helper prototypes for SQ enable/disable and queue lookup.
- Dependencies: NIX scheduler constants (`NIX_TXSCH_LVL_CNT`, `MAX_TXSCHQ_PER_FUNC`) from included common headers.
- Integration role: shared state contract for `qos.c`, `qos_sq.c`, and TC setup callers.
- Risks: fixed-size arrays and bitmaps make the supported QoS scale explicit; callers must respect `OTX2_QOS_MAX_LEAF_NODES`.
- Study notes: the `qid_to_sqmap` array is the link between logical QoS class queues and actual SQ/SMQ programming.

## `sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/nic/qos_sq.c`
- Purpose: lifecycle of QoS-specific send queues, SQB aura/pool allocation, SQ enable/disable, and cleanup/flush for QoS leaf queues.
- Important symbols: `otx2_qos_enable_sq()`, `otx2_qos_disable_sq()`, `otx2_qos_sq_aura_pool_init()`, `otx2_qos_sq_free_sqbs()`, `otx2_qos_ctx_disable()`.
- Dependencies: generic queue memory helpers, NPA/NIX mailbox AQ writes, TX cleanup from `otx2_txrx.c`, and hardware register access from `otx2_reg.h`.
- Integration role: operational backend for QoS class changes in `qos.c`; once a class is mapped to a queue, this file provisions and tears down the actual SQ resources.
- Risks: buffer ownership spans aura/pool state, DMA mappings, queue memory, and CQ cleanup. Disabling a QoS SQ while traffic is active depends on explicit flush and NDC sync ordering.
- Study notes: compare its SQ bring-up/teardown with the normal non-QoS queue path in common driver code to understand what is special for QoS queues.

## `sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/nic/rep.c`
- Purpose: representor driver for RVU eswitch mode, including representor netdevices, TC flower offload plumbing, devlink ports, NAPI/IRQ setup, and PF/VF event notification.
- Important symbols: `rvu_rep_create()/destroy()`, `rvu_rep_setup_tc()`, `rvu_rep_notify_pfvf()`, `rvu_rep_napi_init()`, `rvu_get_rep_cnt()`, and representor ndo ops like `rvu_rep_xmit()`.
- Dependencies: common OTX2 resources, mailbox event messages, devlink, TC flower offload via `otx2_setup_tc_cls_flower()`, and the shared datapath.
- Integration role: reuses the core OTX2 datapath but repackages queues as per-VF representor interfaces managed by an eswitch-style control plane.
- Risks: representor TC setup mutates the shared `priv` fields (`netdev`, `flags`, `pcifunc`, `flow_cfg`) before calling common TC code, so concurrency and context assumptions matter. `rvu_rep_mcam_flow_init()` allocates `flow_cfg` but its failure cleanup is shallow in the visible snippet.
- Study notes: read together with `rep.h`; representor mode is a thin adapter over the common mailbox/datapath, not a separate networking implementation.

## `sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/nic/rep.h`
- Purpose: representor-mode public declarations and per-representor state.
- Important symbols: `struct rep_dev`, `struct rep_stats`, `RVU_REP_VF_INITIALIZED`, `PCI_DEVID_RVU_REP`, and create/destroy/event API prototypes.
- Dependencies: pulls in `otx2_reg.h`, `otx2_txrx.h`, and `otx2_common.h` because representors reuse the standard datapath and resource structures.
- Integration role: defines the object stored in representor netdev private data and the hooks used by the PF-side driver.
- Risks: `rep_dev` contains both datapath and control-plane state; stats are split between cached counters and async mailbox polling.
- Study notes: use `rep_id` and `pcifunc` as the key identity fields when tracing representor queue mapping and event routing.

## `sources/bpf-next/drivers/net/ethernet/marvell/prestera/Kconfig`
- Purpose: Kconfig entrypoints for the Marvell Prestera switch stack and its PCI transport.
- Important symbols/configuration: `CONFIG_PRESTERA` depends on `NET_SWITCHDEV` and VLAN/bridge support, selects `NET_DEVLINK` and `PHYLINK`; `CONFIG_PRESTERA_PCI` depends on `PCI`, `HAS_IOMEM`, and `PRESTERA`, defaulting to `PRESTERA`.
- Dependencies: switchdev/devlink/phylink subsystems are mandatory at config time.
- Integration role: controls whether the core Prestera switch driver and PCI transport object get built.
- Risks: `default PRESTERA` on the PCI transport means enabling the core tends to enable PCI too unless explicitly overridden.
- Study notes: helpful for understanding why the driver expects switchdev/devlink/phylink infrastructure throughout the visible sources.

## `sources/bpf-next/drivers/net/ethernet/marvell/prestera/Makefile`
- Purpose: build composition for Prestera core and PCI modules.
- Important symbols/configuration: `prestera-objs` aggregates many functional units including ACL, flower, matchall, router, span, devlink, and RX/TX; `prestera_pci.o` is built separately under `CONFIG_PRESTERA_PCI`.
- Dependencies: object list shows the architectural split between core switch logic and PCI transport.
- Integration role: the file map is a quick subsystem index for the Prestera driver.
- Risks: none directly, but it shows the visible subset is partial; many referenced symbols live in objects not shown here.
- Study notes: use this object list to locate adjacent logic when following calls from ACL/counter code into hardware or flow handling.

## `sources/bpf-next/drivers/net/ethernet/marvell/prestera/prestera.h`
- Purpose: primary shared header for the Prestera switch driver, defining the switch, device, port, event, flooding, router, LAG, and stats data models.
- Important symbols: `struct prestera_switch`, `prestera_port`, `prestera_device`, `prestera_router`, `prestera_lag`, event enums/structs, and MMIO helpers `prestera_write()/prestera_read()`.
- Dependencies: kernel netdev/workqueue/phylink/devlink infrastructure; many forward declarations reveal subsystem boundaries.
- Integration role: this is the central type contract across the Prestera codebase; ACL/counter code stores pointers into `prestera_switch` and `prestera_port`.
- Risks: very broad header surface increases coupling; state fields are protected by a mix of spinlocks, rwlocks, delayed work, and subsystem-specific rules.
- Study notes: treat `prestera_device` as the FW transport abstraction and `prestera_switch` as the in-kernel orchestration object.

## `sources/bpf-next/drivers/net/ethernet/marvell/prestera/prestera_acl.c`
- Purpose: Prestera ACL engine implementation: rulesets, VTCAM allocation/reuse, rule entry deduplication, counter/policer/jump action construction, and block/port binding.
- Important symbols: `struct prestera_acl`, `prestera_acl_ruleset`, `prestera_acl_rule_entry`, `prestera_acl_vtcam`; public flow is `prestera_acl_ruleset_get()/offload()/bind()` plus `prestera_acl_rule_create()/add()/del()`.
- Dependencies: `rhashtable`, `idr`, hardware operations from `prestera_hw.h`, flow blocks from `prestera_flow.h`, counter subsystem, and ACL definitions from `prestera_acl.h`.
- Integration role: maps Linux offloaded flow rules into Prestera hardware VTCAM entries and shared action objects while tracking ruleset lifetimes per flow block and chain.
- Risks: many shared resources are refcounted across rules, rulesets, VTCAMs, and counters; mistakes here leak hardware objects or double-release them. VTCAM reuse falls back to a “fit existing keymask” heuristic when creation fails, which is subtle and important.
- Study notes: distinguish three layers: ruleset lifecycle, rule lifecycle, and deduplicated hardware rule-entry lifecycle.

## `sources/bpf-next/drivers/net/ethernet/marvell/prestera/prestera_acl.h`
- Purpose: public ACL match/action schema and API for the Prestera ACL subsystem.
- Important symbols: match types in `enum prestera_acl_match_type`, action IDs in `enum prestera_acl_rule_action`, `PRESTERA_ACL_PCL_ID_MAKE`, `struct prestera_acl_match`, `prestera_acl_rule_entry_key`, `prestera_acl_rule_entry_arg`, `prestera_acl_rule`.
- Dependencies: counter subsystem for action counting and general kernel types.
- Integration role: defines the data passed from higher-level flow parsing code into the ACL engine and ultimately to hardware rule programming.
- Risks: flat `rule_match_set*` macros write raw words into protocol-independent match arrays; callers must supply correct endian/field packing.
- Study notes: the PCL ID macros are central because rulesets encode user ID plus chain ID into one match field.

## `sources/bpf-next/drivers/net/ethernet/marvell/prestera/prestera_counter.c`
- Purpose: shared hardware counter block allocator and asynchronous stats polling/cache for Prestera ACL and related clients.
- Important symbols: `struct prestera_counter`, `prestera_counter_block`, `prestera_counter_get()/put()`, `prestera_counter_stats_work()`, `prestera_counter_stats_get()`.
- Dependencies: hardware counter operations from `prestera_hw.h`, ACL client mapping, delayed work, `idr`, refcounts, and mutexes.
- Integration role: provides reusable counter IDs/blocks to action code and periodically harvests hardware stats into a software cache with batched reads.
- Risks: polling is stateful (`curr_idx`, `is_fetching`, `total_read`) and concurrent with allocation/free; the `COUNTER_FLAG_INVALID` path handles counters allocated during an in-flight update and is easy to break. `stats_get()` clears stats after read, so semantics are consume-on-read rather than cumulative.
- Study notes: understand the two-level ownership model: counter object owns block list; each block owns an IDR namespace and cached stats array.

## `sources/bpf-next/drivers/net/ethernet/marvell/prestera/prestera_counter.h`
- Purpose: exported interface for Prestera counter allocation and stats retrieval.
- Important symbols: `struct prestera_counter_stats`, `prestera_counter_get()`, `prestera_counter_put()`, `prestera_counter_stats_get()`, init/fini APIs.
- Dependencies: only kernel types and forward declarations.
- Integration role: narrow API used by ACL action code and switch init/teardown.
- Risks: API contract is implicit here; callers must know that stats reads zero the cached entry and that blocks are reference-counted resources.
- Study notes: pair this header with `prestera_counter.c` to understand lifetime and read semantics before reusing counters in new features.
