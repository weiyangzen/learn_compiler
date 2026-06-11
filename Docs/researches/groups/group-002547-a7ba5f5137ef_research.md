## `sources/bpf-next/drivers/net/ethernet/mediatek/mtk_eth_soc.h`
- Purpose: central hardware contract for the MediaTek Ethernet driver family, defining register offsets, descriptor formats, SoC capability bitmaps, core state structs, and cross-file helper APIs.
- Important symbols/config: large register/mask catalog for FE/PDMA/QDMA/GDMA/PSE/MAC/TRGMII/XMAC/ETHSYS blocks; DMA descriptor structs `mtk_{rx,tx}_dma{,_v2}`; runtime state structs `mtk_eth`, `mtk_mac`, `mtk_{tx,rx}_ring`, `mtk_hw_stats`, `mtk_soc_data`; SoC capability macros such as `MT7622_CAPS`, `MT7988_CAPS`, and required clock bitmaps.
- Dependencies: pulls in Linux networking, DMA, phylink, DIM, BPF/XDP, page-pool, and the PPE API via `mtk_ppe.h`; many macros depend on an in-scope `eth->soc` or `ppe->eth->soc`.
- Integration role: shared by PPE offload, WED acceleration, DMA datapath, phylink/mac handling, and TC offload entrypoints declared at the end of the header.
- Risks/study notes: many macros are version- and context-sensitive, including descriptor field encoders that reference `eth->soc`; packed/aligned descriptor structs are ABI-critical; SoC capability composition is easy to misread because mux/path bits and transport bits are mixed into the same bitmap.

## `sources/bpf-next/drivers/net/ethernet/mediatek/mtk_ppe.c`
- Purpose: implements PPE/FOE table management, including flow entry preparation/commit/clear, hash calculation, idle/accounting reads, cache control, lifecycle start/stop, and L2-subflow handling.
- Important symbols/config: global `ppe_lock`; `mtk_ppe_wait_busy`, `mtk_mib_entry_read`, `mtk_ppe_hash_entry`, `mtk_foe_entry_prepare`, `mtk_foe_entry_set_*`, `mtk_foe_entry_commit`, `__mtk_ppe_check_skb`, `mtk_ppe_start`, `mtk_ppe_stop`; `mtk_flow_l2_ht_params` backs bridge/L2 flow lookup.
- Dependencies: uses `mtk_eth_soc.h`, `mtk_ppe.h`, `mtk_ppe_regs.h`, Linux rhashtable, coherent DMA allocation, DSA metadata, IPv6 helpers, and register accessors from the core Ethernet driver.
- Integration role: this is the PPE backend consumed by TC flower offload, WED/PPE skb-assisted subflow creation, debugfs accounting, and the main Ethernet driver’s reset/startup paths.
- Risks/study notes: `mtk_ppe_deinit()` returns on the first null `eth->ppe[i]`, so later populated PPE instances would be skipped; L2 bridge handling is split between software hash state and lazily created hardware subflows; cache flush and memory barriers are critical to correctness; the single global spinlock serializes all PPE instances.

## `sources/bpf-next/drivers/net/ethernet/mediatek/mtk_ppe.h`
- Purpose: defines the PPE/FOE ABI: bitfields, entry layouts, software flow tracking structs, accounting structs, and exported PPE APIs.
- Important symbols/config: FOE IB1/IB2 field macros for v1/v2 hardware; packet-type and state enums; layout structs `mtk_foe_{bridge,ipv4,ipv6,ipv6_6rd,...}`; size constants `MTK_FOE_ENTRY_V{1,2,3}_SIZE`; runtime structs `mtk_flow_entry` and `mtk_ppe`.
- Dependencies: Linux bitfield/rhashtable APIs and `ETH_ALEN`/network types via transitive kernel headers; callers rely on layout matching hardware exactly.
- Integration role: shared schema between PPE core, debugfs formatting, TC offload builder code, and `mtk_eth_soc.h` inline helpers.
- Risks/study notes: union layout and exact sizes are hardware-facing and must stay synchronized with SoC versions; the software-only bridge key uses `key_end`/`offsetof` tricks for rhashtable key sizing; `mtk_ppe_check_skb()` rate-limits subflow probing via `jiffies` and per-hash timestamps.

## `sources/bpf-next/drivers/net/ethernet/mediatek/mtk_ppe_debugfs.c`
- Purpose: exposes PPE flow table state through debugfs for all entries or only bound entries.
- Important symbols/config: formatting helpers `mtk_foe_entry_state_str`, `mtk_foe_pkt_type_str`, `mtk_print_addr_info`; main walkers `mtk_ppe_debugfs_foe_show`, `mtk_ppe_debugfs_foe_all_show`, `mtk_ppe_debugfs_foe_bind_show`; `mtk_ppe_debugfs_init()` creates `ppeN/entries` and `ppeN/bind`.
- Dependencies: uses `seq_file`, `debugfs`, IPv6 formatting helpers, and the PPE/core header types.
- Integration role: diagnostic surface for PPE offload state, including tuple data, MAC/VLAN metadata, raw `ib1/ib2`, and accounting counters via `mtk_foe_entry_get_mib()`.
- Risks/study notes: output is best-effort and somewhat layout-dependent; for IPv4 route entries the printed `new=` tuple may be uninteresting or zero-filled; debugfs has no locking beyond whatever the PPE helpers provide, so snapshots can race live updates.

## `sources/bpf-next/drivers/net/ethernet/mediatek/mtk_ppe_offload.c`
- Purpose: translates TC flower rules into PPE FOE entries and manages their lifetime/statistics in the driver flow table.
- Important symbols/config: `mtk_flow_data` scratch model; `mtk_flow_ht_params`; builders `mtk_flow_set_ipv{4,6}_addr`, `mtk_flow_offload_mangle_eth`, `mtk_flow_mangle_{ports,ipv4}`, `mtk_flow_set_output_device`; command handlers `mtk_flow_offload_{replace,destroy,stats,cmd}`; TC glue `mtk_eth_setup_tc*`.
- Dependencies: Linux `flow_offload`, `pkt_cls`, DSA, and WED via `mtk_wed.h`; relies on PPE entry setters from `mtk_ppe.c` and device topology helpers like `dev_fill_forward_path()`.
- Integration role: user-visible hardware flow offload path for ingress clsact/flower rules, including bridge flows, VLAN/PPPoE tags, DSA tagging, and optional WDMA/WED steering.
- Risks/study notes: support matrix is narrow by design, requiring `FLOW_DISSECTOR_KEY_META`, ingress binder, specific actions, and valid rewritten Ethernet addresses; WED flow refcounting is coupled to output device resolution; bridge offload and routed/NAT offload take different FOE construction paths.

## `sources/bpf-next/drivers/net/ethernet/mediatek/mtk_ppe_regs.h`
- Purpose: register map and bit definitions for PPE core, flow config, table config, cache/MIB control, and related hardware knobs.
- Important symbols/config: `MTK_PPE_GLO_CFG`, `MTK_PPE_FLOW_CFG`, `MTK_PPE_TB_CFG`, age/bind/keepalive registers, VLAN MTU registers, cache/MIB registers, and scan/keepalive/search-miss enums.
- Dependencies: bit macros from kernel headers; consumed by `mtk_ppe.c` and any low-level PPE diagnostics.
- Integration role: raw register vocabulary for PPE bring-up, stop/reset, MIB access, and runtime policy configuration.
- Risks/study notes: there is an apparent typo in `MTK_PPE_GLO_CFG_MCAST_ENTRIES` using `GNEMASK` instead of `GENMASK`; `MTK_PPE_KEEPALIVE` is defined twice; these are the kinds of low-level header defects that can silently block reuse or future edits.

## `sources/bpf-next/drivers/net/ethernet/mediatek/mtk_star_emac.c`
- Purpose: standalone driver for the MediaTek STAR Ethernet MAC, covering MMIO/regmap setup, DMA rings, MDIO, PHY management, NAPI RX/TX, stats, multicast hash filtering, suspend/resume, and DT probe.
- Important symbols/config: dense MAC/PHY/DMA register definitions; descriptor/ring structs `mtk_star_ring_desc`, `mtk_star_ring`; driver state `mtk_star_priv`; datapath helpers `mtk_star_ring_{pop_tail,push_head}`, DMA map/unmap helpers, `mtk_star_{enable,disable,rx,tx_poll}`, MDIO helpers, and platform `probe`.
- Dependencies: regmap/syscon, clk bulk APIs, DMA API, phylib/MDIO/of_mdio, NAPI, and standard netdev ops/ethtool.
- Integration role: separate Ethernet implementation from the netsys/PPE/WED path, but still part of the same Mediatek driver directory and DT-driven platform support.
- Risks/study notes: TX path only maps and submits the skb linear head while ring accounting considers fragments, so non-linear skb handling looks incomplete in this visible code; MDIO helpers ignore `phy_id`, suggesting a single-bus/single-target assumption; DMA ownership and descriptor reset ordering rely heavily on barriers and exact status-bit semantics.

## `sources/bpf-next/drivers/net/ethernet/mediatek/mtk_wed.c`
- Purpose: implements WED (Wireless Ethernet Dispatch) offload orchestration: hardware registration, attach/detach, DMA/ring/buffer provisioning, reset flows, IRQ setup, RRO/AMSDU support, and TC/WED/PPE coordination.
- Important symbols/config: global `hw_list[3]` and `hw_lock`; per-SoC descriptors `mt7622_data`, `mt7986_data`, `mt7988_data`; attach/start/reset entrypoints such as `mtk_wed_attach`, `mtk_wed_start`, `mtk_wed_reset_dma`, `mtk_wed_add_hw`; buffer/ring allocators for TX BM, RX BM, HWRRO, AMSDU, MIOD/FDBK; `mtk_wed_ppe_check` bridges WED-delivered packets back into PPE subflow logic.
- Dependencies: `linux/soc/mediatek/mtk_wed.h`, `mtk_eth_soc.h`, `mtk_ppe.h`, `mtk_wed.h`, `mtk_wed_wo.h`, platform/DT/syscon/DMA/debugfs, and wireless-driver callbacks embedded in `struct mtk_wed_device`.
- Integration role: shared offload backend between the Ethernet driver and MediaTek WLAN drivers, exporting ops through `mtk_soc_wed_ops`, managing shared hardware instances, and coordinating TC flower offload through the Ethernet PPE path.
- Risks/study notes: reset/start sequencing is highly stateful and version-dependent; correctness depends on many poll loops, barrier-sensitive descriptor formats, and side effects across WED/WDMA/WPDMA/WO blocks; global shared state means lifetime and cross-device ordering matter; fixed-address WO reset handling is very SoC-specific.

## `sources/bpf-next/drivers/net/ethernet/mediatek/mtk_wed.h`
- Purpose: private WED header exposing hardware/runtime structs, lightweight MMIO helpers, version helpers, and build-time stubs when WED support is disabled.
- Important symbols/config: `mtk_wed_soc_data`, `mtk_wed_hw`, `mtk_wed_amsdu`, `mtk_wdma_info`; inline helpers `wed_r32/wed_w32`, `wdma_r32/wdma_w32`, WPDMA ring accessors, and version probes `mtk_wed_is_v{1,2,3}`.
- Dependencies: public SoC WED header `linux/soc/mediatek/mtk_wed.h`, debugfs, regmap, netdevice, and local register definitions from `mtk_wed_regs.h`.
- Integration role: internal boundary between `mtk_wed.c`, WED debugfs, and the Ethernet driver; also provides no-op fallbacks when `CONFIG_NET_MEDIATEK_SOC_WED` or `CONFIG_DEBUG_FS` is off.
- Risks/study notes: most helpers assume ring pointers or MMIO mappings are already valid, so call-site ordering matters; the build-time stubs intentionally erase functionality, which is useful for portability but easy to overlook when reading call sites.

## `sources/bpf-next/drivers/net/ethernet/mediatek/mtk_wed_debugfs.c`
- Purpose: adds debugfs views for WED TX/RX/AMSDU/RTQM/RRO state plus ad hoc register read/write access.
- Important symbols/config: `reg_dump` table format and `DUMP_*` macros; `dump_wed_regs`; show functions `wed_{txinfo,rxinfo,amsdu,rtqm,rro}_show`; `mtk_wed_hw_add_debugfs()` creates per-instance `wedN` directories with `regidx`, `regval`, and state dump files.
- Dependencies: seq_file, public SoC WED types, private `mtk_wed.h`, and `mtk_wed_regs.h`.
- Integration role: operational observability for complex WED state machines and ring plumbing, keyed off `struct mtk_wed_hw`.
- Risks/study notes: `reg_dump.mask` is stored but never applied in `dump_wed_regs()`, so entries created with `DUMP_WED_MASK` print raw register values under field names; several tables show copy/paste smells in the visible code, so some debug output labels may not match the actual register being read.
