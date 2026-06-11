## `sources/bpf-next/drivers/net/ethernet/google/gve/gve_buffer_mgmt_dqo.c`
- Purpose: DQO RX buffer-state allocator/recycler for three backing modes: AF_XDP (`xsk_buff`), page-pool raw addressing (`netmem`), and QPL-backed pages with pagecnt-bias recycling.
- Important symbols: `gve_alloc_buf_state` / `gve_free_buf_state` manage a free-list encoded in `buf_state->next`; `gve_dequeue_buf_state` / `gve_enqueue_buf_state` manage index lists; `gve_get_recycled_buf_state` prefers `recycled_buf_states`, then probes up to 5 `used_buf_states` entries whose page refcount dropped to 0.
- Buffer ownership rules: allocated states are self-pointing (`next == buffer_id`); QPL pages use `INT_MAX` page bias via `gve_alloc_qpl_page_dqo`; page-pool buffers use `page_pool_alloc_netmem` / `page_pool_put_full_netmem`; `gve_reuse_buffer` either clears `netmem` and frees state or decrements bias then attempts page-offset reuse.
- Integration role: feeds RX buffer queue population in `gve_alloc_buffer`, which fills `struct gve_rx_desc_dqo` and is consumed by `gve_rx_post_buffers_dqo` in `gve_rx_dqo.c`.
- Risks/study notes: correctness depends on list invariants and balanced page-bias accounting; QPL recycling only works safely when multiple buffer-sized chunks fit per page and `last_single_ref_offset` logic avoids ambiguous reuse after wraparound; page-pool and QPL paths have materially different lifetime rules.

## `sources/bpf-next/drivers/net/ethernet/google/gve/gve_desc.h`
- Purpose: ABI-facing legacy/GQI transmit and receive descriptor layout definitions plus helper flags/macros.
- Important symbols: `struct gve_tx_pkt_desc`, `gve_tx_mtd_desc`, `gve_tx_seg_desc`, `struct gve_rx_desc`, and `union gve_rx_data_slot`; `static_assert(sizeof(struct gve_rx_desc) == 64)` guards wire format.
- Configuration/constants: TX descriptor type/flag macros (`GVE_TXD_*`, `GVE_TXF_*`), RX padding rule `GVE_RX_PAD == 2`, RX flag encodings (`GVE_RXF_*`), IRQ bits (`GVE_IRQ_*`).
- Integration role: used by `gve_tx.c` and `gve_rx.c` to build/parse descriptors, decide checksum/RSS handling, and manage GQI interrupt acknowledge/mask writes.
- Risks/study notes: all fields are endian-qualified (`__be*`), so call sites must convert consistently; `flags_seq` packs both flags and 3-bit sequence number, and helper `gve_next_seqno` wraps 1..7 rather than 0..7.

## `sources/bpf-next/drivers/net/ethernet/google/gve/gve_desc_dqo.h`
- Purpose: ABI for DQO TX/RX/buffer/completion descriptors and DQO metadata packing.
- Important symbols: `struct gve_tx_pkt_desc_dqo`, `gve_tx_tso_context_desc_dqo`, `gve_tx_general_context_desc_dqo`, `gve_tx_metadata_dqo`, `gve_tx_compl_desc`, `gve_rx_desc_dqo`, `gve_rx_compl_desc_dqo`; multiple `static_assert`s pin hardware sizes.
- Configuration/constants: DQO descriptor dtypes (`0xc`, `0x5`, `0x4`), buffer sizing (`GVE_TX_MAX_BUF_SIZE_DQO`, `GVE_TX_MAX_DATA_DESCS`), completion type values, `GVE_ALT_MISS_COMPL_BIT`, and `GVE_RX_BUF_THRESH_DQO` doorbell threshold.
- Dependencies: explicitly little-endian bitfields only (`#error "Only little endian supported"`); callers in DQO TX/RX paths must respect bitfield packing and generation-bit semantics.
- Integration role: core shared contract for `gve_rx_dqo.c`, `gve_buffer_mgmt_dqo.c`, and DQO TX code declared in `gve_dqo.h`.
- Risks/study notes: bitfield layout is compiler/endianness sensitive; RX completion contains mixed parsing, checksum, RSS, header-split, RSC, and timestamp state, so bugs tend to be interpretation bugs rather than allocation bugs.

## `sources/bpf-next/drivers/net/ethernet/google/gve/gve_dqo.h`
- Purpose: DQO-mode public interface and small inline helpers for doorbells and interrupt moderation.
- Important symbols: function declarations for DQO TX/RX/XDP ring lifecycle and poll routines; `gve_tx_put_doorbell_dqo`, `gve_setup_itr_interval_dqo`, `gve_write_irq_doorbell_dqo`, `gve_set_itr_coalesce_usecs_dqo`.
- Configuration/constants: ITR enable/mask bits, `GVE_TX_IRQ_RATELIMIT_US_DQO`, `GVE_RX_IRQ_RATELIMIT_US_DQO`, `GVE_MAX_ITR_INTERVAL_DQO`, and completion timeout constants for reinjection/deallocation.
- Integration role: included by `gve_main.c` and `gve_ethtool.c`; the ethtool coalesce path writes DQO IRQ doorbells through these helpers, and main NAPI path selects DQO pollers through these declarations.
- Risks/study notes: `gve_setup_itr_interval_dqo` silently truncates to 2us granularity and masks to 12 bits; doorbell indices are device-provided big-endian fields, so incorrect conversion would hit the wrong MMIO slot.

## `sources/bpf-next/drivers/net/ethernet/google/gve/gve_ethtool.c`
- Purpose: ethtool control plane for stats, channels, ring settings, RSS, flow rules, coalescing, tunables, timestamps, and one private flag.
- Important symbols: string tables for stat naming; `gve_get_ethtool_stats` aggregates per-ring software counters plus NIC-reported stats from `priv->stats_report`; `gve_set_channels`, `gve_set_ringparam`, `gve_set_coalesce`, `gve_set_rxfh`, `gve_set_priv_flags`.
- Dependencies: uses queue/ring reconfiguration helpers from `gve_main.c`, adminq flow/RSS helpers, DQO coalesce helpers from `gve_dqo.h`, and RTNL assertion for stats walking.
- Integration role: operational front-end for dynamic reconfiguration. Several setters trigger full queue reallocation via `gve_adjust_config` / `gve_adjust_queues`, so user-space ethtool directly affects datapath layout.
- Risks: stats layout is order-sensitive across string tables and data filling; NIC stats indexing depends on stopped-queue accounting and report format arithmetic, so off-by-one or stale report contents would mislabel values; DQO exposes descriptor counts differently, so some fields are zeroed by design.
- Study notes: XDP imposes queue symmetry constraints in `set_channels`; `report-stats` private flag starts/stops a timer and zeroes only NIC stats storage, not all driver counters.

## `sources/bpf-next/drivers/net/ethernet/google/gve/gve_flow_rule.c`
- Purpose: translate between ethtool RX classifier flow specs and gve adminq flow-rule structures, plus cached lookup helpers.
- Important symbols: `gve_fill_ethtool_flow_spec` maps queried adminq rules back to `ethtool_rx_flow_spec`; `gve_generate_flow_rule` performs the inverse; public helpers are `gve_get_flow_rule_entry`, `gve_get_flow_rule_ids`, `gve_add_flow_rule`, `gve_del_flow_rule`.
- Dependencies: tightly coupled to adminq structs/enums from `gve_adminq.h` and ethtool flow-type constants; cache state lives in `priv->flow_rules_cache`.
- Integration role: ethtool `get_rxnfc` / `set_rxnfc` handlers call into this file; cache sync behavior avoids full rereads unless requested location is outside the cached window.
- Risks: several field mappings are subtle and protocol-specific; the AH/ESP IPv6 generation path uses `usr_ip6_spec` for addresses and appears to assign `rule->key.spi` twice without writing `mask.spi`, which is a high-value line to inspect in a wider review.
- Study notes: driver rejects drop actions (`RX_CLS_FLOW_DISC`) and queue IDs beyond configured RX queues; only parsed protocol-specific flows are supported.

## `sources/bpf-next/drivers/net/ethernet/google/gve/gve_main.c`
- Purpose: driver backbone for PCI probe/remove, admin/device-resource setup, queue memory lifecycle, NAPI/IRQ handling, resets, XDP/XSK registration, RSS cache init, and runtime feature toggles.
- Important symbols: probe/setup path (`gve_probe`, `gve_init_priv`, `gve_setup_device_resources`), queue lifecycle (`gve_open`, `gve_close`, `gve_queues_start`, `gve_queues_stop`, `gve_adjust_config`), reset path (`gve_reset`, `gve_reset_and_teardown`, `gve_reset_recovery`), NAPI pollers (`gve_napi_poll`, `gve_napi_poll_dqo`), XDP/XSK management (`gve_xdp`, `gve_set_xdp`, pool enable/disable).
- Dependencies: orchestrates nearly every other visible file plus adminq/register helpers; switches behavior heavily on queue format (`GQI` vs `DQO`, `QPL` vs raw addressing).
- Integration role: central owner of `struct gve_priv`, workqueue/service task, MSI-X notification blocks, stats report DMA buffer, per-queue registration, and netdev ops/stat ops/queue-mgmt ops.
- Risks: many error paths intentionally trigger reset instead of local cleanup, so recovery assumptions matter; queue reconfiguration closes old queues only after allocating new ones, which reduces downtime but raises temporary memory pressure; XDP, header-split, HW-GRO, RX buffer size, and queue counts have hard compatibility constraints enforced here.
- Study notes: single-RX-queue stop/start uses whole-device quiescence; DQO interrupt rescheduling is CPU-affinity aware; reset clears some counters (`interface_up/down`, `stats_report_trigger_cnt`) after incrementing `reset_cnt`, which matters when interpreting stats across resets.

## `sources/bpf-next/drivers/net/ethernet/google/gve/gve_ptp.c`
- Purpose: minimal NIC-clock/PTP support for periodic NIC timestamp sampling and RX hardware timestamp expansion.
- Important symbols: `gve_clock_nic_ts_read` issues adminq timestamp report and updates `last_sync_nic_counter`; `gve_ptp_do_aux_work` reschedules a 250ms calibration loop; `gve_init_clock` / `gve_teardown_clock` manage PTP object and DMA report buffer.
- Dependencies: adminq NIC timestamp reporting, kernel PTP clock registration, and `gve_priv` reset/adminq state bits.
- Integration role: `gve_main.c` conditionally initializes this when `nic_timestamp_supported`; RX DQO code later consumes `last_sync_nic_counter` to reconstruct full timestamps from 32-bit completion values.
- Risks: `gettimex64` and `settime64` are unimplemented (`-EOPNOTSUPP`), so this is not a fully steerable PHC; timestamp expansion accuracy depends on resync staying within roughly the documented ~2s ambiguity window.
- Study notes: teardown releases PTP first, then frees DMA buffer; auxiliary work skips reads during reset or when adminq is not OK.

## `sources/bpf-next/drivers/net/ethernet/google/gve/gve_register.h`
- Purpose: BAR0 fixed-register layout and status/driver bit definitions.
- Important symbols: `struct gve_registers` with device/adminq/MMIO fields; device status flags for reset, link, report-stats, and device-is-reset; driver status flags for run/reset.
- Dependencies: used by probe/setup for reading queue limits and writing driver version, and by service/reset paths for status polling.
- Integration role: low-level ABI bridge between PCI BAR mapping in `gve_main.c` and the rest of the driver’s admin/control machinery.
- Risks/study notes: register struct mixes big-endian words with single-byte fields; all status accesses must use the correct `ioread32be`/`iowrite32be` or equivalent helpers.

## `sources/bpf-next/drivers/net/ethernet/google/gve/gve_rx.c`
- Purpose: GQI RX datapath, including descriptor consumption, page/QPL refill, skb/XDP handling, fragment assembly, and ring alloc/free/start/stop.
- Important symbols: allocation/lifecycle (`gve_rx_alloc_ring_gqi`, `gve_rx_prefill_pages`, `gve_rx_write_doorbell`), packet path (`gve_rx`, `gve_clean_rx_done`, `gve_rx_poll`), buffer recycling helpers (`gve_rx_can_recycle_buffer`, `gve_rx_flip_buff`, `gve_rx_refill_buffers`), and XDP redirect/tx helpers.
- Dependencies: descriptor ABI from `gve_desc.h`, queue/resource helpers from `gve_main.c`, and generic XDP/XSK interfaces.
- Integration role: implements the non-DQO RX backend selected by `gve_main.c`; maintains per-packet context for multi-fragment packets and updates software counters consumed by stats code.
- Risks: pagecnt-bias logic must stay consistent with copy/flip/recycle decisions; incomplete multi-fragment packets or unexpected sequence numbers trigger reset; QPL mode may copy to a secondary pool when direct reuse is unsafe, trading memory pressure for correctness.
- Study notes: XDP only runs on single-fragment packets here; small packets may take `rx_copybreak` copy path; QPL raw-addressing behavior differs sharply in refill semantics.

## `sources/bpf-next/drivers/net/ethernet/google/gve/gve_rx_dqo.c`
- Purpose: DQO RX ring lifecycle and datapath, including header-split handling, page-pool/QPL/XSK buffer consumption, XDP, RSC/GRO completion, and RX timestamp extraction.
- Important symbols: ring setup/reset (`gve_rx_alloc_ring_dqo`, `gve_rx_init_ring_state_dqo`, `gve_rx_post_buffers_dqo`), packet processing (`gve_rx_dqo`, `gve_rx_poll_dqo`, `gve_rx_complete_skb`), buffer-to-skb helpers (`gve_rx_append_frags`, `gve_rx_copy_ondemand`, `gve_skb_add_rx_frag`), timestamp helpers (`gve_rx_get_hwtstamp`, `gve_xdp_rx_timestamp`).
- Dependencies: DQO descriptor ABI, DQO buffer-management file, page-pool/netmem APIs, XDP/XSK, and PTP state from `gve_ptp.c`.
- Integration role: DQO-mode RX backend used by `gve_main.c`; it consumes completion descriptors, advances buffer/completion queue heads/generation bits, reposts buffers, and exposes timestamp metadata to both skb and XDP consumers.
- Risks: descriptor validation is strict and invalid `buf_id` / allocation-state mismatch is fatal to the packet; header-split plus `net_iov` page-pool buffers has a special fallback/error path; on-demand copy mode is triggered when QPL buffer reuse pressure rises, which is a key performance inflection point.
- Study notes: hardware timestamp expansion uses the last polled NIC clock sample and a signed 32-bit delta; RSC packets require `gso_size` synthesis or the stack will reject jumbo post-GRO packets.

## `sources/bpf-next/drivers/net/ethernet/google/gve/gve_tx.c`
- Purpose: GQI TX datapath for normal skb transmit, XDP/XSK transmit, descriptor completion cleanup, and FIFO/QPL management when raw DMA is unavailable.
- Important symbols: FIFO subsystem (`gve_tx_fifo_init`, `gve_tx_alloc_fifo`, `gve_tx_free_fifo`), skb transmit paths (`gve_tx_add_skb_copy`, `gve_tx_add_skb_no_copy`, `gve_tx`), cleanup (`gve_clean_tx_done`, `gve_clean_xdp_done`, `gve_tx_poll`, `gve_xdp_poll`), XDP/XSK (`gve_xdp_xmit_gqi`, `gve_xdp_xmit_one`, `gve_xsk_tx_poll`).
- Dependencies: legacy descriptor ABI from `gve_desc.h`, queue resources/counters from `gve_main.c`, DMA mapping APIs, and XDP/XSK support.
- Integration role: normal netdev `ndo_start_xmit` for GQI mode and the TX side of XDP redirect/AF_XDP zero-copy; cleanup feeds queue wakeups and byte/packet stats used elsewhere.
- Risks: two transmit modes have very different failure surfaces: copy mode depends on FIFO space/alignment bookkeeping, while raw-addressing mode depends on DMA mapping success and unmap correctness; metadata descriptor insertion for `skb->l4_hash` changes descriptor count and cleanup indexing.
- Study notes: queue stopping is proactive via `gve_maybe_stop_tx`; completion polling uses event counters rather than descriptor ownership bits; XDP queue entries reuse the same ring object type but are cleaned via separate `xdp_frame`/XSK completion logic.
