## `sources/bpf-next/drivers/infiniband/hw/hfi1/ipoib_main.c`
- Purpose: wraps the generic RDMA/IPoIB netdevice with HFI1-specific lifecycle, multicast, queue, and private-state setup.
- Important symbols:
  - `qpn_from_mac()` derives the QPN from bytes 1..3 of `dev_addr`; this mapping is central to device lookup and multicast attachment.
  - `hfi1_ipoib_dev_init()/uninit()` delegate to original `netdev_ops`, then register/unregister the netdev in HFI1’s `dev_tbl` via `hfi1_netdev_add_data()/remove_data()`.
  - `hfi1_ipoib_dev_open()/stop()` acquire/release the `rvt_qp`, enable/disable shared RX queues and TX NAPI, and guard against missing QP with `-EINVAL`.
  - `hfi1_ipoib_setup_rn()` fills `struct rdma_netdev` hooks (`send`, `tx_timeout`, multicast attach/detach, `set_id`), initializes TX/RX resources, and replaces `netdev->netdev_ops` with HFI1 wrappers.
  - `hfi1_ipoib_rn_get_params()` gates support on `RDMA_NETDEV_IPOIB`, AIP capability, available netdev contexts, and valid `port_num`.
- Dependencies: relies on `ipoib.h`, `hfi.h`, the `rvt_*` QP lookup/refcount APIs, `ib_query_pkey()`, and netdev RX/TX helpers implemented in the adjacent files.
- Integration role: entry point that binds RDMA netdev allocation to HFI1 queueing/resource management; the rest of IPoIB TX/RX logic assumes this setup populated `priv`, `priv->qp`, `priv->txqs`, and shared RX state.
- Risks:
  - QPN is encoded from MAC bytes; any mismatch with upstream MAC/QPN conventions breaks device-table lookup and multicast association.
  - `hfi1_ipoib_dev_stop()` returns early if `priv->qp` is already NULL, so underlying `ndo_stop()` is skipped in that path.
  - Open/stop sequencing depends on refcounting and RCU correctness around `rvt_lookup_qpn()`.
- Study notes: trace initialization order: original ndo init/open first, HFI1 registration second; teardown is the reverse. The multicast helpers repeat QPN lookup instead of using `priv->qp`, so attach/detach work even outside the open path if lookup succeeds.

## `sources/bpf-next/drivers/infiniband/hw/hfi1/ipoib_rx.c`
- Purpose: small RX-side helper layer for building IPoIB `skb`s and managing HFI1 netdev receive queue initialization.
- Important symbols:
  - `copy_ipoib_buf()` sets `skb->protocol` from the payload, copies bytes, sets `mac_header` to the pseudo-header length, and strips `HFI1_IPOIB_ENCAP_LEN`.
  - `prepare_frag_skb()` uses `napi_alloc_frag()` + `build_skb()` for larger buffers and falls back to `napi_alloc_skb()`.
  - `hfi1_ipoib_prepare_skb()` chooses normal vs frag-backed skb based on `SKB_WITH_OVERHEAD(PAGE_SIZE)`.
  - `hfi1_ipoib_rxq_init()/deinit()` are thin wrappers over `hfi1_netdev_rx_init()/destroy()` plus AIP RSM init/deinit.
- Dependencies: uses NAPI skb allocation APIs, `netdev.h`, `ipoib.h`, and HFI1 AIP receive-side setup helpers.
- Integration role: converts HFI1 receive buffers into Linux networking packets and ties shared HFI1 receive queues to IPoIB device lifetime.
- Risks:
  - `copy_ipoib_buf()` assumes the protocol field is at the start of `data`; malformed encapsulation would mis-parse `skb->protocol`.
  - Large-frame allocation behavior depends on frag availability; failure falls back but can still drop on allocation failure.
- Study notes: RX queue setup is shared infrastructure, not per-netdev dedicated contexts; `enabled/netdevs` reference counting lives in `netdev_rx.c`.

## `sources/bpf-next/drivers/infiniband/hw/hfi1/ipoib_tx.c`
- Purpose: implements HFI1 IPoIB transmit queueing, SDMA descriptor construction, completion handling, flow steering, and backpressure.
- Important symbols:
  - Circular-buffer helpers `CIRC_ADD/NEXT/PREV`, `hfi1_txreq_from_idx()`, and counters `sent_txreqs`/`complete_txreqs` define TX ring ownership.
  - Queue flow control uses `hfi1_ipoib_ring_hwat()/lwat()`, `hfi1_ipoib_stop_txq()/wake_txq()`, and atomic flags `ring_full`, `stops`, `no_desc`.
  - TX completion path: SDMA callback `hfi1_ipoib_sdma_complete()` marks `tx->complete`; NAPI poll `hfi1_ipoib_poll_tx_ring()` frees skbs and advances the ring.
  - Descriptor building is split into `hfi1_ipoib_build_ib_tx_headers()`, `hfi1_ipoib_build_ulp_payload()`, and `hfi1_ipoib_build_tx_desc()`.
  - Send path `hfi1_ipoib_send()` validates MTU, derives flow (`sl_to_sc`, queue mapping, entropy), and chooses single-submit vs list batching based on `netdev_xmit_more()`.
  - Resource lifetime is owned by `hfi1_ipoib_txreq_init()/deinit()`, which allocate per-TXQ rings, per-entry SDMA headers, `iowait`, and TX NAPI.
- Dependencies: pulls in SDMA, verbs, tracepoints, `ipoib.h`; heavily uses HFI1 hardware helpers like `sdma_send_txreq()`, `create_pbc()`, `hfi1_make_ib_hdr()`, `sdma_select_engine_sc()`, `iowait_*()`.
- Integration role: core data plane for HFI1 IPoIB transmit. It bridges Linux skb queues to Omni-Path packet headers and SDMA engines, and exposes timeout diagnostics via `hfi1_ipoib_tx_timeout()`.
- Risks:
  - Concurrency is subtle: head/tail and completion flags rely on `smp_load_acquire()/smp_store_release()`.
  - Queue-stop logic depends on fixed TX ring size while `tx_queue_len` can change at runtime; code explicitly caps thresholds, but this remains a maintenance-sensitive area.
  - Error handling often converts hard failures into `NETDEV_TX_OK` after dropping/freeing skb; debugging real carrier issues relies on stats and tracepoints.
  - `hfi1_ipoib_napi_tx_disable()` drains rings after `napi_disable()`, so shutdown ordering matters if completions are still arriving.
- Study notes: follow the three layers separately: skb-to-header construction, ring accounting, and SDMA backpressure (`sleep/wakeup/flush_txq`). The flow-switch path is also important because SDMA engine selection is cached per TXQ.

## `sources/bpf-next/drivers/infiniband/hw/hfi1/mad.c`
- Purpose: large MAD processor for HFI1, covering OPA/IB subnet management, performance management, trap generation, port state transitions, counter reporting/clearing, congestion control, and validation logic.
- Important symbols/configuration:
  - Generic helpers: `reply()`, `smp_length_check()`, `check_mkey()`, `is_local_mad()`, `opa_local_smp_check()`, `hfi1_pkey_validation_pma()`.
  - Trap subsystem: `struct trap_node`, trap queues per priority class, `send_trap()`, `hfi1_handle_trap_timer()`, and specific trap emitters such as `hfi1_bad_pkey()`, `hfi1_cap_mask_chg()`, `hfi1_sys_guid_chg()`.
  - Port/state management: transition tables `physical_state_transitions` and `logical_state_transitions`, plus `set_port_states()` and `__subn_set_opa_portinfo()` enforcing legal OPA state changes.
  - OPA SMA handlers: `__subn_get/set_opa_*` functions for NodeDesc, NodeInfo, PortInfo, PKey table, SC/SL/VL maps, PSI, cable info, buffer control, VL arbitration, LED info, congestion settings, congestion logs, CC tables, and aggregate MADs.
  - PMA handlers: `pma_get_opa_portstatus()`, `pma_get_opa_datacounters()`, `pma_get_opa_porterrors()`, `pma_get_opa_errorinfo()`, and corresponding clear/set handlers; legacy IB PMA is handled by `process_perf()`.
  - Counter conversion helpers: `tx_link_width()`, `get_xmit_wait_counters()`, `a0_portstatus()`, `a0_datacounters()` convert raw wait counters into flit-time units and apply hardware-specific corrections.
  - Top-level dispatch: `hfi1_process_mad()` selects OPA vs IB base version, then `hfi1_process_opa_mad()` / `hfi1_process_ib_mad()` branch on management class and method.
- Dependencies: deep integration with `hfi.h`, `qp.h`, `mad.h`, `trace.h`, RDMA core types, device CSR/counter helpers, FM table helpers, QP/port state helpers, timer/workqueue infrastructure, and congestion-control state stored in `struct hfi1_pportdata`.
- Integration role: this is the control-plane implementation for HFI1. It is the bridge between incoming MADs from the RDMA core and device configuration/state/counter side effects. Many user-visible management behaviors terminate here.
- Risks:
  - Very broad surface area; small mistakes can violate OPA/IB management semantics or break interoperability.
  - Numerous paths validate length, attr_mod, and port masks manually; off-by-one or mask mistakes would be protocol-visible.
  - Concurrency is mixed: RCU, spinlocks, timers, and device state transitions all interact here.
  - Several operations intentionally ignore unsupported fields or return zeroed data in some cases; behavior must match spec expectations exactly.
  - Counter reset and error-info reset logic is split across PMA handlers and link-up handling (`clear_linkup_counters()`), which is easy to regress.
- Study notes: best approached by subsystem:
  - MAD dispatch and validation first.
  - OPA SMA get/set families second.
  - PMA/counter reporting third.
  - Trap/congestion-control subsystems last.
  The file contains many spec-derived tables and policy decisions; those are the highest-value spots to cross-check against protocol documentation.

## `sources/bpf-next/drivers/infiniband/hw/hfi1/mad.h`
- Purpose: HFI1-local definitions for OPA MAD processing: trap constants, notice payload layouts, congestion-control data structures, PMA helpers, buffer-control layouts, and attribute-modifier macros.
- Important symbols/configuration:
  - OPA trap IDs (`OPA_TRAP_*`) and trap-144 change flags.
  - `struct opa_mad_notice_attr`, which overlays trap payload variants for multiple notice types.
  - Congestion-control types: `struct opa_hfi1_cong_log`, `struct opa_congestion_setting_attr`, `struct ib_cc_table_attr`, `struct cc_state`.
  - Attribute-modifier extraction macros `OPA_AM_*` used heavily by `mad.c`.
  - Counter conversion helpers `get_link_speed()` and `convert_xmit_counter()`.
- Dependencies: includes RDMA OPA/IB headers and `opa_compat.h`; paired tightly with implementations in `mad.c`.
- Integration role: provides the binary-layout contract and helper macros for MAD parsing/formatting. Many structures here are effectively ABI-facing because they describe wire payloads.
- Risks:
  - Duplicate macro blocks exist (`OPA_MAX_PREEMPT_CAP`, `OPA_VLARB_*` repeated), which is harmless if values stay identical but is maintenance debt.
  - `OPA_AM_CI_ADDR_SMASK` and `OPA_AM_CI_LEN_SMASK` use `OPA_CI_ADDR_SHIFT` / `OPA_CI_LEN_SHIFT` names that are not defined in this header; correctness depends on external definitions.
  - Packed layouts must stay exactly aligned with protocol expectations.
- Study notes: when reading `mad.c`, keep this header open; most opaque structs and modifier macros originate here.

## `sources/bpf-next/drivers/infiniband/hw/hfi1/mmu_rb.c`
- Purpose: interval-tree/MMU-notifier helper for tracking user virtual address ranges and asynchronously removing cached objects when mappings are invalidated or evicted.
- Important symbols:
  - `INTERVAL_TREE_DEFINE(...)` builds the interval-tree primitives over `struct mmu_rb_node`.
  - `hfi1_mmu_rb_register()/unregister()` allocate the handler, register/unregister the MMU notifier, and manage workqueue-backed deferred deletion.
  - `hfi1_mmu_rb_insert()` inserts non-overlapping intervals and links them into an LRU list.
  - `hfi1_mmu_rb_get_first()` and `__mmu_rb_search()` search by address range, optionally using a caller-provided `filter`.
  - `hfi1_mmu_rb_release()`, `release_nolock()`, `release_immediate()`, and `handle_remove()` implement two-stage deletion so removal callbacks may sleep outside MMU notifier context.
  - `mmu_notifier_range_start()` removes overlapping nodes on invalidation and queues them for deferred cleanup.
- Dependencies: Linux MMU notifier API, interval tree macros, workqueues, krefs, list/rbtree primitives, and HFI1 tracepoints.
- Integration role: generic infrastructure for HFI1 features that pin or cache VA ranges and need invalidation on unmap/mprotect-like events.
- Risks:
  - Current task must match `handler->mn.mm`; register/insert/evict rely on `current->mm` checks and will fail silently or with `-EPERM` otherwise.
  - Removal callback rules are strict: `filter`/`evict` must not sleep; only `remove` may sleep.
  - Lifetime correctness depends on callers honoring kref semantics and not invoking release paths while holding `handler->lock`.
- Study notes: the design separates fast lookup/invalidations under a spinlock from slow cleanup on a workqueue. The LRU list is also the eviction order.

## `sources/bpf-next/drivers/infiniband/hw/hfi1/mmu_rb.h`
- Purpose: public interface for the MMU notifier + interval-tree cache described in `mmu_rb.c`.
- Important symbols:
  - `struct mmu_rb_node`: tracked interval with `addr`, `len`, cached `__last`, rb-tree node, list entry, handler pointer, and kref.
  - `struct mmu_rb_ops`: callback contract for `filter`, `remove`, and `evict`.
  - `struct mmu_rb_handler`: owns the MMU notifier, tree root, lock, LRU/delete lists, work item, workqueue, and callback context.
  - Exported APIs: register/unregister/insert/release/evict/get_first.
- Dependencies: `hfi.h` for core kernel types/macros and the surrounding driver environment.
- Integration role: boundary between generic interval/MM invalidation logic and subsystem-specific object removal policies.
- Risks: API comments encode critical locking/sleeping rules; misuse would cause deadlocks or invalid sleeps in notifier context.
- Study notes: `root` is explicitly cacheline-aligned; the handler layout is tuned for lock contention and lookup performance.

## `sources/bpf-next/drivers/infiniband/hw/hfi1/msix.c`
- Purpose: allocates MSI-X vectors, requests IRQs for general/SDMA/receive-context/netdev paths, programs interrupt remapping, and tears everything down.
- Important symbols:
  - `msix_initialize()` computes total vector count as `1 + num_sdma + n_krcv_queues + num_netdev_contexts`, allocates PCI IRQ vectors, and sets up the tracking bitmap/table.
  - `msix_request_irq()` is the common allocator: picks a free vector, requests the PCI IRQ, stores metadata, and applies affinity via `hfi1_get_irq_affinity()`.
  - `msix_request_general_irq()`, `msix_request_sdma_irq()`, `msix_request_rcd_irq()`, and `msix_netdev_request_rcd_irq()` are typed wrappers.
  - `enable_sdma_srcs()` turns on per-engine interrupt sources after vector assignment.
  - `msix_free_irq()` and `msix_clean_up_interrupts()` release IRQs and vectors.
  - `msix_netdev_synchronize_irq()` synchronizes netdev RX IRQs before shutdown/disable.
- Dependencies: PCI MSI-X APIs, interrupt handlers from elsewhere (`general_interrupt`, `sdma_interrupt`, `receive_context_interrupt*`), affinity helpers, SDMA/netdev context accessors, and device-specific remap helpers.
- Integration role: central IRQ-resource manager for the HFI1 device. Netdev and SDMA setup code assume these helpers perform vector allocation and hardware mapping.
- Risks:
  - `msix_request_irq()` returns `-EINVAL` for invalid `type` after already marking a bitmap bit; current callers appear to pass valid types, but the function itself does not roll back in that path.
  - Initialization hard-fails if total vectors reach/exceed `CCE_NUM_MSIX_VECTORS`.
  - Cleanup ordering matters: free IRQ handlers before freeing vectors.
- Study notes: general IRQ is required to be vector 0; that invariant is checked explicitly.

## `sources/bpf-next/drivers/infiniband/hw/hfi1/msix.h`
- Purpose: declarations for MSI-X setup/teardown and netdev-specific IRQ helpers.
- Important symbols: `msix_initialize()`, `msix_request_irqs()`, `msix_clean_up_interrupts()`, per-resource request helpers, `msix_free_irq()`, `msix_netdev_synchronize_irq()`, and `msix_netdev_request_rcd_irq()`.
- Dependencies: `hfi.h`.
- Integration role: small interface layer used by core device init and netdev receive-context setup.
- Risks: none in the header itself; correctness depends on the lifetime rules in `msix.c`.
- Study notes: separation between generic device IRQ allocation and netdev receive-context IRQ requests is intentional.

## `sources/bpf-next/drivers/infiniband/hw/hfi1/netdev.h`
- Purpose: declarations and small helpers for the shared HFI1 “netdev RX” abstraction used by IPoIB/netdevice acceleration.
- Important symbols:
  - `struct hfi1_netdev_rxq`: NAPI + backpointer to shared RX object + receive context.
  - `struct hfi1_netdev_rx`: owns the dummy netdev, RX queues, RMT index tracking, per-id `xarray` device table, and atomic enable/netdev reference counts.
  - `HFI1_MAX_NETDEV_CTXTS` and `NUM_NETDEV_MAP_ENTRIES` cap the receive-context side.
  - Inline helpers expose queue count, context lookup, and RMT index state.
  - API surface covers receive-queue lifecycle, queue enable/disable, shared object allocation, and xarray-backed data registration/lookup.
- Dependencies: `hfi.h`, Linux netdevice APIs, `xarray`.
- Integration role: shared infrastructure beneath HFI1 IPoIB devices. It abstracts a pool of RX contexts/NAPI instances and a lookup table keyed by QPN-like IDs.
- Risks: `enabled` and `netdevs` are separate counters with different semantics; callers need to pair init/destroy and enable/disable correctly.
- Study notes: the device table is explicitly described as being needed for IPoIB VLAN-style identification.

## `sources/bpf-next/drivers/infiniband/hw/hfi1/netdev_rx.c`
- Purpose: implements shared receive-context allocation, NAPI/IRQ setup, queue enable/disable, and xarray-backed netdev data registration for HFI1 netdev consumers.
- Important symbols:
  - `hfi1_netdev_setup_ctxt()` configures a receive context for netdev usage: receive handler map, eager buffers, tail handling, and `HFI1_RCVCTRL_*` bits.
  - `hfi1_netdev_allocate_ctxt()/deallocate_ctxt()` create/free `hfi1_ctxtdata`, set capability flags, and release IRQ/pkey/TID resources.
  - `hfi1_num_netdev_contexts()` sizes the netdev context pool from available contexts, per-node CPUs, AIP capability, and `HFI1_MAX_NETDEV_CTXTS`.
  - `hfi1_netdev_rxq_init()/deinit()` allocate per-queue state, attach NAPI to a dummy netdev, and request netdev receive IRQs.
  - `hfi1_netdev_rx_init()/destroy()` reference-count users of the shared RX pool.
  - `hfi1_alloc_rx()/free_rx()` allocate the shared `hfi1_netdev_rx` object and dummy netdev.
  - `hfi1_netdev_enable_queues()/disable_queues()` reference-count queue activation and coordinate NAPI + interrupt enable/disable under `hfi1_mutex`.
  - `hfi1_netdev_add/remove/get/get_first_data()` expose the xarray mapping used by upper layers.
- Dependencies: SDMA/verbs/hfi internals, netdevice/NAPI APIs, MSI-X helpers, context allocation helpers, and the global `hfi1_mutex`.
- Integration role: owns the actual hardware receive contexts that IPoIB devices share. `ipoib_rx.c` and `ipoib_main.c` only wrap this layer.
- Risks:
  - `hfi1_netdev_disable_queues()` uses `atomic_dec_if_positive(&rx->enabled)` and returns early on positive result; shutdown semantics depend on the exact counter transition behavior.
  - Error unwind in `hfi1_netdev_rxq_init()` is careful but complex because it mixes NAPI, IRQs, and context refs.
  - Dummy netdev/NAPI approach means receive processing is decoupled from any specific upper netdev, which can complicate tracing.
- Study notes: there are two distinct shared resources: the RX context pool (`netdevs` refcount) and temporary queue activation (`enabled` refcount). Keep them separate when following call flows.

## `sources/bpf-next/drivers/infiniband/hw/hfi1/opa_compat.h`
- Purpose: local compatibility header for OPA-specific definitions not present in the generic kernel IB core.
- Important symbols:
  - OPA SMA/PMA attribute IDs used by `mad.c`.
  - `OPA_PM_STATUS_REQUEST_TOO_LARGE`.
  - Helpers `port_states_to_logical_state()` and `port_states_to_phys_state()`.
  - `enum opa_port_phys_state`, extending IB physical-state meanings with OPA-specific `OFFLINE` and `TEST`.
- Dependencies: expects OPA port-info types/macros from included kernel headers.
- Integration role: compatibility shim so the driver can implement OPA management behavior without waiting on core-kernel symbol availability.
- Risks: local compatibility headers can diverge from upstream/core definitions over time.
- Study notes: this file is intentionally narrow; it mainly supports the MAD code’s protocol constants and state decoding.

## `sources/bpf-next/drivers/infiniband/hw/hfi1/opfn.c`
- Purpose: implements OPFN, an Omni-Path RC-QP feature negotiation mechanism, currently wired for TID RDMA negotiation.
- Important symbols:
  - `struct hfi1_opfn_type` defines per-feature hooks for request/response/reply/error handling.
  - `hfi1_opfn_handlers[]` currently only registers `STL_VERBS_EXTD_TID_RDMA`.
  - `opfn_conn_request()` builds and posts an `IB_WR_OPFN` compare-swap against `HFI1_VERBS_E_ATOMIC_VADDR`, encoding the capability code in the low nibble.
  - `opfn_conn_response()` handles incoming OPFN requests and writes response data into `rvt_ack_entry::atomic_data`.
  - `opfn_conn_reply()` finalizes an outstanding negotiation and marks capabilities completed.
  - `opfn_conn_error()` clears all negotiated/in-progress features on QP error.
  - `opfn_qp_init()` seeds OPFN request bits when RC QPs transition to RTS with supported PMTU/capability conditions.
  - `opfn_trigger_conn_request()` notices peer support via BTH1 extended bit and starts negotiation.
  - `opfn_init()/exit()` own the dedicated high-priority per-CPU workqueue.
- Dependencies: QP private state from `hfi.h`/`qp.h`, TID RDMA handlers from elsewhere, workqueues, tracing, and the verbs send path.
- Integration role: feature-negotiation side channel layered on top of RC atomic operations; lets both peers converge on optional HFI1 behavior without ULP involvement.
- Risks:
  - Only one OPFN request may be in progress (`priv->opfn.curr`); lost replies or unexpected errors rely on retry/reschedule behavior.
  - Low-nibble capability encoding and bitmask math must stay aligned with `enum hfi1_opfn_codes`.
  - Error handling aggressively clears negotiated features when QP enters error state.
- Study notes: follow the state machine fields in `priv->opfn`: `extended`, `requested`, `completed`, `curr`. That is the real protocol state.

## `sources/bpf-next/drivers/infiniband/hw/hfi1/opfn.h`
- Purpose: interface and protocol notes for OPFN support.
- Important symbols/configuration:
  - Documentation block explains the protocol: BTH1 extended bit, reserved compare-swap address `U64_MAX`, and `IB_WR_OPFN`.
  - `enum hfi1_opfn_codes` currently enumerates `TID_RDMA` only.
  - `struct hfi1_opfn_data` stores per-QP negotiation state and a work item.
  - Public hooks: request worker, response/reply/error handlers, QP init hook, trigger hook, and global init/exit.
- Dependencies: Linux workqueues, verbs headers, RDMAVT QP types.
- Integration role: contract between generic HFI1 QP code and the OPFN implementation in `opfn.c`.
- Risks: protocol is HFI1/OPA-specific and piggybacks on reserved/extended semantics; compatibility depends on both peers implementing it consistently.
- Study notes: the header’s doc comment is the clearest summary of why the implementation uses compare-swap and the special virtual address.
