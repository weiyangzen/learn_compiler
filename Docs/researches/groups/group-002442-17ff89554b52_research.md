## `sources/bpf-next/drivers/net/ethernet/cisco/enic/enic_res.c`
Purpose: ENIC resource/control-plane glue for reading firmware config, issuing NIC/VLAN/RSS devcmds, sizing queues, allocating queue/CQ/interrupt objects, and selecting extended CQ entry size.
Important symbols/configuration: `enic_get_vnic_config()` pulls `struct vnic_enet_config` fields via `vnic_dev_spec()`, clamps WQ/RQ/CQ sizes, aligns WQ/RQ counts to 32, bounds MTU and interrupt coalescing. `enic_get_res_counts()` snapshots firmware-advertised resource counts and detects admin-channel presence. `enic_init_vnic_resources()` wires RQ/WQ to CQ indices and CQs to interrupt vectors based on `VNIC_DEV_INTR_MODE_*`. `enic_alloc_vnic_resources()` picks RQ CQ descriptor size from `enic->ext_cq`, allocates WQ/RQ/CQ/INTR rings, and hooks legacy PBA for INTx. `enic_ext_cq()` capability-probes `CMD_CQ_ENTRY_SIZE_SET`, chooses highest supported size via `fls(a1) - 1`, and programs hardware.
Dependencies/integration: built on `vnic_dev_cmd/spec/get_res_count/get_intr_mode`, `vnic_{wq,rq,cq,intr}_{alloc,init,free}`, descriptor structs from `*_enet_desc.h`, and ENIC-local constants/macros from `enic.h`/`enic_res.h`.
Risks: `enic_ext_cq()` chooses the highest set CQ size bit without validating against driver-side consumers beyond known enums; unexpected firmware bitmaps would be risky. Queue-count/resource-count trust is firmware-driven. `CMD_NIC_CFG_CHK` is only used when UDP RSS bits are requested, so other invalid NIC config combinations may rely on firmware silently accepting them.
Study notes: this file defines the central queue topology assumptions: RQ CQs occupy `[0..rq_count-1]`, WQ CQs occupy `[rq_count..rq_count+wq_count-1]`, and MSI-X IO interrupts are one-per-CQ while MSI/INTx collapse to interrupt 0.

## `sources/bpf-next/drivers/net/ethernet/cisco/enic/enic_res.h`
Purpose: ENIC resource constants plus inline helpers for encoding WQ/RQ descriptors and public declarations for resource-management entry points.
Important symbols/configuration: queue sizing limits (`ENIC_MIN_*`, `ENIC_MAX_*`), MTU bounds, filter-count constants, and `ENIC_SETTING(enic, f)` for testing `vnic_enet_config.flags`. Inline helpers `enic_queue_wq_desc_*()` specialize WQ descriptor setup for plain send, checksum, L4 checksum, and TSO; `enic_queue_rq_desc()` encodes receive descriptors and posts them.
Dependencies/integration: wraps `wq_enet_desc_enc()`, `rq_enet_desc_enc()`, `vnic_wq_post()`, and `vnic_rq_post()`. Consumers are higher TX/RX paths that want simple descriptor emission APIs.
Risks: helpers hardcode `desc_skip_cnt = 1`, `compressed_send = 0`, and mostly `cq_entry = eop`; advanced hardware features beyond that model would need other paths. `ENIC_SETTING()` assumes config flags are already loaded.
Study notes: this header is the small but important ABI bridge between skb/page state and the wire-format descriptors defined in `wq_enet_desc.h` and `rq_enet_desc.h`.

## `sources/bpf-next/drivers/net/ethernet/cisco/enic/enic_rq.c`
Purpose: ENIC receive completion handling for page-pool-backed RQs, including CQ decode, checksum/RSS/VLAN propagation into `skb`, error accounting, and NAPI GRO delivery.
Important symbols/configuration: `enic_rq_cq_desc_dec()` decodes 16/32/64-byte CQ layouts and uses `rmb()` after reading `type_color`. `cq_enet_rq_desc_dec()` extracts packet metadata from the common first 15 bytes. `enic_rq_set_skb_flags()` sets `skb_set_hash()`, `CHECKSUM_UNNECESSARY`, `csum_level`, and VLAN accel tags, with VXLAN/encap handling keyed off `enic->vxlan.patch_level`. `enic_rq_alloc_buf()` allocates/reuses page-pool pages and posts RQ descriptors. `enic_rq_cq_service()` walks CQ entries until color flips or budget is met.
Dependencies/integration: depends on `vnic_rq`, `vnic_cq`, page pool APIs, NAPI/GRO, CQ descriptor formats from `cq_enet_desc.h`, and ENIC stats/layout from `enic.h`.
Risks: CQ decode `switch` has no default case; invalid `enic->ext_cq` would leave outputs undefined. RX processing only handles successful single-packet `eop && bytes_written > 0`; other shapes are treated as truncation. Static locals in `gmac` do not apply here, but this file still assumes one completion corresponds to one page-backed fragment chain. VXLAN interpretation is patch-level specific and tightly coupled to firmware semantics.
Study notes: the memory-ordering comment around color-bit reads is critical; the driver relies on hardware writing color last and software treating it as the completion-validity latch.

## `sources/bpf-next/drivers/net/ethernet/cisco/enic/enic_rq.h`
Purpose: minimal public interface for ENIC-specific receive queue operations.
Important symbols/configuration: exports `enic_rq_cq_service()`, `enic_rq_alloc_buf()`, and `enic_free_rq_buf()`.
Dependencies/integration: used by broader ENIC RX/NAPI code and by generic `vnic_rq` cleanup/fill paths.
Risks: no struct definitions here; callers must already include the right ENIC/vNIC headers.
Study notes: this header indicates ENIC overlays device-specific buffer lifecycle on top of generic `vnic_rq`.

## `sources/bpf-next/drivers/net/ethernet/cisco/enic/enic_wq.c`
Purpose: ENIC transmit completion handling, including CQ decode differences for extended WQ rings, DMA unmap/free, and queue wakeups.
Important symbols/configuration: `enic_wq_cq_desc_dec()` decodes CQ `completed_index`, using a 14-bit mask when `ext_wq` is true (`cq->ring.size > ENIC_MAX_WQ_DESCS_DEFAULT`). `enic_free_wq_buf()` chooses `dma_unmap_single()` for SOP descriptors and `dma_unmap_page()` otherwise, then frees the skb on EOP-owned buffer. `enic_wq_service()` locks a queue, drains completed WQ entries with `vnic_wq_service()`, and wakes the netdev subqueue when descriptor availability crosses `MAX_SKB_FRAGS + ENIC_DESC_MAX_SPLITS`.
Dependencies/integration: uses generic `vnic_wq` and `vnic_cq`, ENIC queue stats, and Linux TX queue stop/wake APIs.
Risks: `ext_wq` is inferred from ring byte size, not an explicit hardware capability field, so descriptor-count/descriptor-size mismatches would affect completion decode. Completion handling assumes queue index in CQ is trustworthy.
Study notes: this file is the TX-side peer of `enic_rq.c`; the main ENIC-specific logic is completion-index width handling and skb lifetime cleanup.

## `sources/bpf-next/drivers/net/ethernet/cisco/enic/enic_wq.h`
Purpose: public declarations for ENIC-specific transmit completion helpers.
Important symbols/configuration: exports `enic_free_wq_buf()` and `enic_wq_cq_service()`.
Dependencies/integration: consumed by the main ENIC transmit/NAPI/interrupt paths.
Risks: none visible beyond requiring callers to provide valid `struct enic`/`struct vnic_wq`.
Study notes: very small surface; all policy lives in `enic_wq.c`.

## `sources/bpf-next/drivers/net/ethernet/cisco/enic/rq_enet_desc.h`
Purpose: wire-format definition and encoder/decoder for a 16-byte ENIC receive queue descriptor.
Important symbols/configuration: `struct rq_enet_desc` contains DMA `address` and packed `length_type`. `RQ_ENET_LEN_BITS` is 14 and `RQ_ENET_TYPE_BITS` is 2. `rq_enet_desc_enc()` and `rq_enet_desc_dec()` pack/unpack length/type fields.
Dependencies/integration: used by `enic_queue_rq_desc()` and generic RQ posting logic; format must match device DMA expectations.
Risks: length is capped to 14 bits; callers must not exceed hardware limits. No validation is performed on type values beyond masking.
Study notes: this is a compact hardware ABI header; correctness depends on endian conversions and bitfield packing staying exact.

## `sources/bpf-next/drivers/net/ethernet/cisco/enic/vnic_cq.c`
Purpose: generic completion queue resource management for vNIC devices.
Important symbols/configuration: `vnic_cq_alloc_with_type()` hooks the MMIO control block via `vnic_dev_get_res()` and allocates a descriptor ring. `vnic_cq_init()` programs ring base/size and CQ control registers, including interrupt routing. `vnic_cq_clean()` resets software indices, MMIO head/tail/color, and clears the ring.
Dependencies/integration: depends on `vnic_dev` DMA-ring allocation and `struct vnic_cq_ctrl` MMIO layout.
Risks: no explicit hardware quiesce before reprogramming is visible here; callers must sequence disable/cleanup correctly.
Study notes: CQ setup is fully register-programmed here; higher ENIC layers only choose parameters.

## `sources/bpf-next/drivers/net/ethernet/cisco/enic/vnic_cq.h`
Purpose: CQ MMIO layout, software CQ state, and inline CQ traversal helpers.
Important symbols/configuration: `struct vnic_cq_ctrl` defines register offsets; `struct vnic_cq` carries ring metadata, color tracking, interrupt offset, and RX adaptive-coalescing counters/timestamps. `vnic_cq_to_clean()` and `vnic_cq_inc_to_clean()` implement software ring walking with color flip on wrap.
Dependencies/integration: used by ENIC RX/TX completion service and by `vnic_cq.c`.
Risks: inline traversal assumes descriptor ring memory is contiguous and correctly sized; corrupted `desc_size`/`desc_count` would break address math.
Study notes: `pkt_size_counter` and coalescing fields show that CQ objects also store runtime RX tuning state, not just descriptor management.

## `sources/bpf-next/drivers/net/ethernet/cisco/enic/vnic_dev.c`
Purpose: core vNIC device abstraction for resource discovery, DMA ring allocation, devcmd/devcmd2 transport, firmware/notify/stats helpers, device lifecycle commands, and feature/configuration commands.
Important symbols/configuration: `vnic_dev_discover_res()` parses BAR resource tables for normal or management vNICs and populates `vdev->res[]`. `_vnic_dev_cmd()` and `_vnic_dev_cmd2()` implement two firmware command transports with polling/timeouts and explicit barriers. `vnic_devcmd_init()` prefers DEVCMD2, falling back to DEVCMD1. Many helpers wrap specific commands: MAC/VLAN/filter ops, notify buffer registration, reset/open/init/enable/deinit, provisioning info, overlay offload control, classifier TLVs, RSS hash-type capability.
Dependencies/integration: depends on `vnic_resource.h`, `vnic_devcmd.h`, `vnic_wq` for DEVCMD2 queues, coherent DMA allocation, and ENIC logging/macros.
Risks: transport code is timing-sensitive and polls with fixed microsecond loops. Resource discovery trusts firmware-provided offsets/counts except for limited bounds checks. `vnic_dev_notify_ready()` loops until checksum stabilizes, which is correct but can spin if firmware writes continuously. Several helpers cache coherent buffers for lifetime of `vnic_dev`, so unregister paths must run.
Study notes: this is the control-plane backbone for ENIC. The proxy mechanism (`PROXY_BY_INDEX`/`PROXY_BY_BDF`) and DEVCMD2 ring protocol are the key nontrivial parts.

## `sources/bpf-next/drivers/net/ethernet/cisco/enic/vnic_dev.h`
Purpose: public vNIC device model, ring abstraction, command entry points, and compatibility accessors.
Important symbols/configuration: fallback `readq()/writeq()` for platforms lacking them; ring alignment constants (`VNIC_DESC_*`); `enum vnic_dev_intr_mode`; `struct vnic_dev_ring`; `struct vnic_dev` state including resources, notify/stats/fw DMA buffers, proxy state, interrupt coalescing conversion info, and DEVCMD2 controller.
Dependencies/integration: included nearly everywhere in the ENIC/vNIC stack.
Risks: structure layout is central ABI for in-tree users; changes ripple widely. `VNIC_DESC_MAX_COUNT` default interacts with ring-allocation helpers when count is zero.
Study notes: use this header to map how control-plane state is shared across queue, interrupt, and firmware-command subsystems.

## `sources/bpf-next/drivers/net/ethernet/cisco/enic/vnic_devcmd.h`
Purpose: firmware command ABI definition: command encoding, command IDs, status/error enums, shared structures, filter TLVs, DEVCMD2 ring/result formats, and overlay/feature enums.
Important symbols/configuration: `_CMDC*` macros pack direction/flags/vNIC type/number. `enum vnic_devcmd_cmd` enumerates commands like `CMD_DEV_SPEC`, `CMD_NIC_CFG`, `CMD_NOTIFY`, `CMD_CAPABILITY`, `CMD_INITIALIZE_DEVCMD2`, `CMD_CQ_ENTRY_SIZE_SET`, etc. `struct vnic_devcmd`, `struct vnic_devcmd2`, and `struct devcmd2_result` define the MMIO/ring command transport ABI. Filter structs and TLVs underpin `vnic_dev_classifier()`.
Dependencies/integration: consumed heavily by `vnic_dev.c` and ENIC control-plane code; command numbers must match firmware.
Risks: this is effectively hardware/firmware ABI. Bit encodings, structure packing, and enum values must remain exact. Comments note overloaded command number `1` for old/new FW info.
Study notes: when studying ENIC feature setup, this file tells which behaviors are synchronous vs `NOWAIT`, which arguments are read/write, and which features are capability-probed first.

## `sources/bpf-next/drivers/net/ethernet/cisco/enic/vnic_enet.h`
Purpose: ENIC device-specific configuration block and feature/mode flag definitions read from firmware.
Important symbols/configuration: `struct vnic_enet_config` contains queue counts, MTU, interrupt mode/type/usec, loopback tag, `num_arfs`, and max ring sizes. Feature flags `VENETF_*` cover TSO/LRO/RXCSUM/TXCSUM/RSS/RSS hash types/loopback/VXLAN. Interrupt modes/types define firmware preferences.
Dependencies/integration: `enic_get_vnic_config()` reads this structure field-by-field via `CMD_DEV_SPEC`; `ENIC_SETTING()` in `enic_res.h` consumes the flags.
Risks: comments show later fields were added (`max_*_ring`, `rdma_rsvd_lkey`), so partial firmware support is expected and callers must tolerate zero/unset values.
Study notes: this is not MMIO-mapped access here; it is a logical config schema exposed through device-specific command reads.

## `sources/bpf-next/drivers/net/ethernet/cisco/enic/vnic_intr.c`
Purpose: generic interrupt-control resource hookup and programming.
Important symbols/configuration: `vnic_intr_alloc_with_type()` binds interrupt MMIO resources. `vnic_intr_init()` programs coalescing timer/type, mask-on-assertion, and zero credits. `vnic_intr_coalescing_timer_set()` uses `vnic_dev_intr_coal_timer_usec_to_hw()` conversion.
Dependencies/integration: used by ENIC resource initialization after interrupt mode selection and timer clamping.
Risks: relies on prior population of `vdev->intr_coal_timer_info`; wrong conversion factors would misprogram coalescing.
Study notes: simple file; the subtle part is that coalescing timers are specified in microseconds at call sites but written as hardware cycles here.

## `sources/bpf-next/drivers/net/ethernet/cisco/enic/vnic_intr.h`
Purpose: interrupt MMIO register layout plus inline mask/credit helpers.
Important symbols/configuration: `struct vnic_intr_ctrl`, `struct vnic_intr`; inline APIs for mask/unmask, returning interrupt credits, reading credits, and reading legacy PBA status. `vnic_intr_return_credits()` packs `credits`, `unmask`, and `reset_timer` into one register write.
Dependencies/integration: called from interrupt/NAPI completion paths elsewhere in ENIC.
Risks: credit return protocol is hardware-specific; misuse can lose interrupts or leave queues masked.
Study notes: credit-based interrupt handling is explicit here, unlike simpler line-based NICs.

## `sources/bpf-next/drivers/net/ethernet/cisco/enic/vnic_nic.h`
Purpose: bitfield schema for `CMD_NIC_CFG` and helper to assemble it.
Important symbols/configuration: masks/shifts for RSS default CPU, RSS hash type/bits/base CPU, RSS enable, TSO IPID split, and ingress VLAN strip. `vnic_set_nic_cfg()` packs these into a `u32`.
Dependencies/integration: `enic_set_nic_cfg()` uses this helper before issuing `CMD_NIC_CFG`/`CMD_NIC_CFG_CHK`.
Risks: no validation of caller-provided bit ranges beyond masking; out-of-range values are truncated.
Study notes: use together with `vnic_dev_capable_rss_hash_type()` and `CMD_CAPABILITY` comments to understand what firmware should accept.

## `sources/bpf-next/drivers/net/ethernet/cisco/enic/vnic_resource.h`
Purpose: BAR resource-table schema and resource-type enum for vNIC devices.
Important symbols/configuration: magic/version constants for normal and management vNIC mappings, `enum vnic_res_type`, `struct vnic_resource_header`, `struct mgmt_barmap_hdr`, and `struct vnic_resource { type, bar, bar_offset, count; }`.
Dependencies/integration: parsed by `vnic_dev_discover_res()` to discover queue/CQ/interrupt/devcmd/control regions.
Risks: resource-type values are firmware ABI; sparse numbering (`SRIOV_INTR = 45`, admin resources at 49+) matters.
Study notes: this file explains why `vnic_dev_get_res()` sometimes strides by 128 bytes and sometimes returns a base resource directly.

## `sources/bpf-next/drivers/net/ethernet/cisco/enic/vnic_rq.c`
Purpose: generic receive queue object implementation: ring allocation, software buffer bookkeeping blocks, init/enable/disable/clean primitives.
Important symbols/configuration: `vnic_rq_alloc_bufs()` builds circular `vnic_rq_buf` lists over block allocations. `vnic_rq_alloc_with_type()` hooks MMIO control, disables queue, allocates DMA ring, then allocates software buffers. `vnic_rq_init_start()` programs ring base/size, CQ binding, error interrupt registers, fetch/posted indices, and aligns `to_use`/`to_clean` with hardware fetch index. `vnic_rq_disable()` intentionally disables twice to work around stale mini-cache descriptors. `vnic_rq_clean()` frees all buffers, re-syncs with current `fetch_index`, rewrites `posted_index`, and rewrites `enable=0`.
Dependencies/integration: used by ENIC RX allocation and by generic cleanup/fill helpers in `vnic_rq.h`.
Risks: disable sequence is hardware-quirk sensitive. Software buffer block topology depends on correct `desc_count`. Surprise-removal handling only special-cases `fetch_index == 0xFFFFFFFF`.
Study notes: this layer is hardware-generic within the Cisco vNIC family; ENIC-specific page-pool semantics live above it.

## `sources/bpf-next/drivers/net/ethernet/cisco/enic/vnic_rq.h`
Purpose: RQ MMIO layout, buffer metadata, queue traversal/posting helpers, and public API.
Important symbols/configuration: `struct vnic_rq_ctrl`; `struct vnic_rq_buf` includes DMA/page/skb metadata, index, descriptor pointer, and page-pool-related `offset/truesize`. Inline helpers manage avail/used counts, next descriptor/index, posting with periodic `posted_index` doorbells (`VNIC_RQ_RETURN_RATE` default `0xf`), servicing to a completion index, and fill loops.
Dependencies/integration: generic RQ code and ENIC RX code both consume this header.
Risks: `vnic_rq_post()` only updates `posted_index` every 16 descriptors by default; callers must ensure hardware is eventually doorbelled during low-traffic or partial fills through index pattern progression.
Study notes: unlike WQ posting, RQ posting rate-limits MMIO writes, which matters for performance analysis.

## `sources/bpf-next/drivers/net/ethernet/cisco/enic/vnic_rss.h`
Purpose: fixed-size RSS key and CPU indirection-table host-side layouts.
Important symbols/configuration: `ENIC_RSS_LEN` is 40 bytes via 4 keys × 10 bytes each; unions expose both byte-structured and raw `u64[]` views for DMA transport.
Dependencies/integration: used with `enic_set_rss_key()` and `enic_set_rss_cpu()` devcmds.
Risks: layout assumes firmware expects padded 64-bit chunks, not tightly packed 40/128 bytes.
Study notes: this is transport/storage schema only; no hashing policy logic is present.

## `sources/bpf-next/drivers/net/ethernet/cisco/enic/vnic_stats.h`
Purpose: firmware statistics dump schema.
Important symbols/configuration: `struct vnic_tx_stats`, `struct vnic_rx_stats`, `struct vnic_stats`; mostly monotonically increasing 64-bit counters plus reserved space.
Dependencies/integration: `vnic_dev_stats_dump()` allocates/fills this structure via `CMD_STATS_DUMP`.
Risks: host code must treat it as DMA-filled firmware ABI; reserved fields suggest versioning room.
Study notes: this is separate from software-maintained per-queue stats visible in ENIC RX/TX code.

## `sources/bpf-next/drivers/net/ethernet/cisco/enic/vnic_vic.c`
Purpose: helpers for constructing VIC provisioning-info blobs with TLVs.
Important symbols/configuration: `vic_provinfo_alloc()` allocates and seeds OUI/type/length. `vic_provinfo_add_tlv()` appends TLVs in network byte order, bounds-checks against `VIC_PROVINFO_MAX_TLV_DATA`, and uses `unsafe_memcpy()` for the flexible-array payload. `vic_provinfo_size()` computes total serialized size.
Dependencies/integration: relies on structures/constants from `vnic_vic.h`; intended for provisioning commands such as `CMD_INIT_PROV_INFO2`.
Risks: callers must supply already-correct value byte order/format for TLV payloads. The max-size calculation is strict; overflow returns `-ENOMEM`.
Study notes: small utility layer, but it encodes an on-the-wire control structure rather than a kernel-internal format.

## `sources/bpf-next/drivers/net/ethernet/cisco/enic/vnic_vic.h`
Purpose: provisioning-info ABI declarations for VIC TLV blobs.
Important symbols/configuration: Cisco OUI/type constants, enums for generic TLV types and OS types, packed `struct vic_provinfo` with flexible TLV array, helper macro `VIC_PROVINFO_ADD_TLV`, and size caps.
Dependencies/integration: paired with `vnic_vic.c`; payload eventually goes through provisioning devcmds.
Risks: all integer fields are documented as network byte order, so host code must convert explicitly.
Study notes: useful when tracing provisioning support in ENIC control paths not shown here.

## `sources/bpf-next/drivers/net/ethernet/cisco/enic/vnic_wq.c`
Purpose: generic work queue object implementation: ring allocation, buffer bookkeeping, init/enable/disable/clean primitives, and a special allocator for DEVCMD2.
Important symbols/configuration: `vnic_wq_alloc_bufs()` builds doubly-linked circular `vnic_wq_buf` lists. `enic_wq_devcmd2_alloc()` binds a WQ object directly to `RES_TYPE_DEVCMD2`. `enic_wq_init_start()` programs ring base/size, fetch/posted indices, CQ binding, and error interrupt registers. `vnic_wq_disable()` polls `running` with 10us delays up to 1000 iterations. `vnic_wq_clean()` reclaims used descriptors and resets queue MMIO indices.
Dependencies/integration: shared by ENIC TX data path and `vnic_dev.c` DEVCMD2 transport.
Risks: DEVCMD2 allocation reuses WQ infrastructure but skips buffer-block allocation beyond the ring; callers must understand that difference. Cleanup assumes `vnic_wq_desc_used()` accurately reflects hardware ownership.
Study notes: the dual use for TX data and firmware-command transport is the main architectural point.

## `sources/bpf-next/drivers/net/ethernet/cisco/enic/vnic_wq.h`
Purpose: WQ MMIO layout, buffer metadata, DEVCMD2 controller structure, inline posting/doorbell/service helpers, and public API.
Important symbols/configuration: `struct vnic_wq_ctrl`, `struct vnic_wq_buf`, `struct devcmd2_controller`. Inline helpers expose avail/used counts, next descriptor, explicit `vnic_wq_doorbell()`, posting with `desc_skip_cnt`, and completion servicing until `completed_index`.
Dependencies/integration: used by ENIC TX paths and DEVCMD2 initialization.
Risks: `vnic_wq_post()` does not doorbell; callers must explicitly ring via `vnic_wq_doorbell()` or other higher-level logic. `desc_skip_cnt` supports multi-descriptor occupancy but completion servicing increments `desc_avail` one per traversed buffer.
Study notes: compared with RQ, WQ posting is caller-driven and more flexible, reflecting TX-side descriptor composition needs.

## `sources/bpf-next/drivers/net/ethernet/cisco/enic/wq_enet_desc.h`
Purpose: wire-format definition and encoder/decoder for 16-byte ENIC transmit descriptors.
Important symbols/configuration: `struct wq_enet_desc` fields for address, length, MSS/loopback, header-length/flags, VLAN tag. Bit definitions cover offload mode, EOP, CQ entry generation, FCoE encap, VLAN insert. `wq_enet_desc_enc()` and `_dec()` perform exact packing/unpacking.
Dependencies/integration: used by `enic_queue_wq_desc_*()` and therefore by the TX path; must match hardware DMA ABI.
Risks: multiple semantics share packed fields; mistakes in offload mode or `mss/header_length` pairing would corrupt TX offload behavior.
Study notes: this header is the TX descriptor contract; offload mode constants map directly to checksum/TSO helper variants in `enic_res.h`.

## `sources/bpf-next/drivers/net/ethernet/cortina/Kconfig`
Purpose: Kconfig entry for Cortina Gemini Ethernet support.
Important symbols/configuration: `NET_VENDOR_CORTINA` vendor gate and `GEMINI_ETHERNET` tristate depending on `OF` and `HAS_IOMEM`, selecting `PHYLIB` and `CRC32`.
Dependencies/integration: controls whether `gemini.o` builds and whether DT/platform-based Gemini support is offered.
Risks: no explicit dependency on `NETDEVICES` is shown here because it is expected from higher menu context.
Study notes: the driver is positioned as OF/platform-specific and PHYLIB-based.

## `sources/bpf-next/drivers/net/ethernet/cortina/Makefile`
Purpose: build glue for Cortina ethernet drivers.
Important symbols/configuration: `obj-$(CONFIG_GEMINI_ETHERNET) += gemini.o`.
Dependencies/integration: ties the Kconfig symbol to the single translation unit.
Risks: none visible.
Study notes: confirms the Gemini driver is a monolithic source file in this subset.

## `sources/bpf-next/drivers/net/ethernet/cortina/gemini.c`
Purpose: full platform Ethernet driver for Cortina/StorLink Gemini GMAC hardware, covering probe/remove, PHY integration, DMA queue management, NAPI RX, TX mapping/completion, interrupt handling, ethtool ops, and shared free-queue management across two ports.
Important symbols/configuration: `struct gemini_ethernet` is global shared state; `struct gemini_ethernet_port` holds per-port MMIO, NAPI, queues, stats, and PHY state. RX/TX defaults are queue-order based (`DEFAULT_GMAC_RXQ_ORDER`, `DEFAULT_GMAC_TXQ_ORDER`, `DEFAULT_RX_BUF_ORDER`). `geth_setup_freeq()` and `geth_fill_freeq()` manage the shared software free queue with per-page fragment refcounting. `gmac_setup_rxq()`/`gmac_setup_txqs()` allocate coherent descriptor rings and bind hardware queue headers. `gmac_map_tx_bufs()` configures checksum/TSO/TOE-related descriptor bits. `gmac_rx()` rebuilds fragment-backed skbs from RX descriptors and queue pages. `gmac_irq()` multiplexes error/TX/RX/MIB/overrun interrupts; RX optionally uses `hrtimer` coalescing. `gmac_351x_ops` and `gmac_351x_ethtool_ops` expose the runtime interface.
Dependencies/integration: depends on DT child devices, `PHYLIB`, `crc32`, coherent DMA, NAPI/GRO, and register/descriptor definitions from `gemini.h`. Global/port platform drivers coordinate parent `cortina,gemini-ethernet` and child `cortina,gemini-ethernet-port` nodes.
Risks: several static locals inside hot-path helpers (`static struct gmac_queue_page *gpage; static struct sk_buff *skb;`) are function-scoped but shared across calls/ports, which is concurrency-sensitive and unusual for NAPI/IRQ code. Queue-page lookup is linear over all freeq pages. Freeq lifetime is shared across ports and resize is blocked if the sibling port is running. RX/TX descriptors and page references are managed manually; bugs here would cause leaks or DMA misuse. TX checksum/TSO behavior has frame-type-specific fallbacks and assumptions about hardware TOE behavior.
Study notes: this file combines both MAC and DMA/queue control. For study, trace open path as: probe -> `gmac_init()` -> `gmac_open()` -> resize/setup freeq -> setup RXQ/TXQs -> enable NAPI/DMA/IRQs. The shared freeq and dual-driver-parent/child structure are the main architectural features.

## `sources/bpf-next/drivers/net/ethernet/cortina/gemini.h`
Purpose: Gemini hardware register map, interrupt bits, queue header layouts, descriptor formats, and software helper macros.
Important symbols/configuration: global/GMAC register offsets, queue-ID constants, RW pointer macros, interrupt bit definitions, packed unions for DMA control, queue base/size, TX/RX descriptors, GMAC config/status/filter registers, and non-TOE queue headers. Descriptor/control bit names such as `TSS_*`, `SOF_BIT`, `EOF_BIT`, RX checksum/status enums, and `CONFIG0_*` constants define the hardware ABI used throughout `gemini.c`.
Dependencies/integration: this header is the single hardware definition source for the Gemini driver.
Risks: extensive union/bitfield use assumes compiler layout compatible with intended 32-bit register views; the code mostly writes/reads `bits32`, mitigating some risk. Wrong constants here would break every DMA/register operation.
Study notes: when reading `gemini.c`, this header is essential for decoding descriptor word fields and interrupt routing decisions.

## `sources/bpf-next/drivers/net/ethernet/davicom/Kconfig`
Purpose: Kconfig entries for Davicom Ethernet drivers in this subtree.
Important symbols/configuration: vendor gate `NET_VENDOR_DAVICOM`; `DM9000` tristate with architecture constraints and `CRC32`/`MII`; optional `DM9000_FORCE_SIMPLE_PHY_POLL`; `DM9051` tristate depending on SPI and selecting `CRC32`, `MDIO`, `PHYLIB`, `REGMAP_SPI`.
Dependencies/integration: governs build exposure of `dm9000` and `dm9051`.
Risks: `DM9000_FORCE_SIMPLE_PHY_POLL` explicitly warns it is invalid with external PHYs.
Study notes: only configuration/build metadata is present here; no driver implementation is included in the prompt.

## `sources/bpf-next/drivers/net/ethernet/davicom/Makefile`
Purpose: build glue for Davicom drivers.
Important symbols/configuration: `obj-$(CONFIG_DM9000) += dm9000.o` and `obj-$(CONFIG_DM9051) += dm9051.o`.
Dependencies/integration: pairs directly with the Davicom Kconfig symbols.
Risks: none visible.
Study notes: confirms both Davicom drivers build as separate objects; no further source was provided in this work item.
