## `sources/bpf-next/drivers/net/ethernet/rocker/rocker_main.c`
- Purpose: core PCI/netdev driver for the Rocker switch. It owns device probe/remove, MMIO register tests, MSI-X setup, DMA rings, command/event transport, netdev operations, NAPI, switchdev/FIB/notifier plumbing, and dispatch into a “world” implementation.
- Important symbols: `struct rocker_wait`, DMA ring helpers (`rocker_desc_*`, `rocker_dma_ring_*`), command path `rocker_cmd_exec()`, event handlers (`rocker_event_*`), per-port lifecycle (`rocker_port_open/stop/xmit`), world dispatch table `rocker_world_ops[]`, PCI entrypoints `rocker_probe()` / `rocker_remove()`.
- Dependencies: Linux PCI/DMA/MSI-X APIs, NAPI/netdev/switchdev/FIB notifier infrastructure, and Rocker-local ABI from `rocker_hw.h`, `rocker.h`, `rocker_tlv.h`. Most hardware interaction is via register offsets/macros and TLV-encoded command/event payloads.
- Integration role: this file is the control-plane hub. It exposes ports as Linux netdevices, translates control operations into Rocker TLV commands, feeds asynchronous events back into carrier/FDB logic, and delegates switching behavior to `rocker_ofdpa_ops`.
- Risks: `rocker_wait_event_timeout()` ignores its `timeout` argument and always waits `HZ / 10`; `rocker_dma_rings_fini()` frees `event_ring` buffers with `DMA_BIDIRECTIONAL` after allocating them as `DMA_FROM_DEVICE`; `rocker_port_change_mtu()` updates `dev->mtu` before the hardware command succeeds and does not restore on failure; the TX path linearizes only when frag count exceeds `ROCKER_TX_FRAGS_MAX`, so TLV space pressure still falls through to drop/error handling.
- Study notes: follow the ring ownership protocol first (`head`, `tail`, gen bit, credits), then `rocker_cmd_exec()` for synchronous command semantics, then world callbacks for bridge/FDB/FIB behavior. The driver assumes all ports share one hardware “mode/world”.

## `sources/bpf-next/drivers/net/ethernet/rocker/rocker_ofdpa.c`
- Purpose: OF-DPA-like “world” implementation layered on top of `rocker_main.c`. It builds hardware flow/group programming, VLAN/FDB/neighbor state, bridge/OVS behavior, and IPv4 route offload.
- Important symbols: software table entries (`struct ofdpa_flow_tbl_entry`, `struct ofdpa_group_tbl_entry`, `struct ofdpa_fdb_tbl_entry`, `struct ofdpa_neigh_tbl_entry`), programming helpers `ofdpa_flow_tbl_*` and `ofdpa_group_*`, port state machine helpers (`ofdpa_port_vlan*`, `ofdpa_port_stp_update()`, `ofdpa_port_fdb()`), and exported ops `rocker_ofdpa_ops`.
- Dependencies: Rocker TLV command ABI, switchdev bridge/FDB events, ARP/neighbour core, IPv4 FIB notifier data, and Linux hash tables/timers. It relies on `rocker_cmd_exec()` for all actual hardware installs/removals.
- Integration role: converts Linux bridge, VLAN, FDB, neighbour, and route state into OF-DPA flow/group entries. It is the single mode currently registered in `rocker_world_ops[]`, so Rocker device functionality depends on this file for policy.
- Risks: many state updates modify software tables before or alongside hardware programming, so failed command submissions can leave software/hardware divergence; `ofdpa_fib4_abort()` deletes routing flows while iterating the same hash under lock, so this is an especially sensitive recovery path; neighbour and FDB refresh/remove paths use async/nowait flags heavily, making ordering races plausible.
- Study notes: track three layers: software caches, generated TLVs, then hardware semantics. The internal VLAN mechanism is key: VID 0 is represented by a per-port/per-bridge internal VLAN, which affects untagged bridging, CPU groups, and router MAC rules.

## `sources/bpf-next/drivers/net/ethernet/rocker/rocker_tlv.c`
- Purpose: minimal TLV encoding/parsing implementation for the Rocker command/event ABI.
- Important symbols: `rocker_tlv_parse()` walks a flat TLV buffer into an indexed attribute table; `rocker_tlv_put()` appends an aligned TLV into a descriptor buffer.
- Dependencies: TLV layout helpers/macros from `rocker_tlv.h` and descriptor definitions from `rocker_hw.h` / `rocker.h`.
- Integration role: every command builder in `rocker_main.c` and `rocker_ofdpa.c` uses this file’s encoder; every event/response parser relies on its table-building parser.
- Risks: duplicate attribute types overwrite prior pointers in `tb[]`; no deep validation beyond basic bounds; caller-managed `desc_info->tlv_size` correctness is critical.
- Study notes: this file is intentionally tiny; most semantics live in the caller’s type-specific `ROCKER_TLV_*` constants and nesting discipline.

## `sources/bpf-next/drivers/net/ethernet/rocker/rocker_tlv.h`
- Purpose: inline TLV ABI helpers and iteration macros for Rocker descriptors.
- Important symbols: alignment constants (`ROCKER_TLV_ALIGNTO`, `ROCKER_TLV_HDRLEN`), iterators (`rocker_tlv_for_each`, `rocker_tlv_for_each_nested`), typed getters/putters, nesting helpers (`rocker_tlv_nest_start/end/cancel`), and descriptor parsers (`rocker_tlv_parse_desc()`).
- Dependencies: `struct rocker_tlv` and `struct rocker_desc_info` from Rocker headers.
- Integration role: establishes the binary contract used by both driver core and OF-DPA world. Its helper API hides padding/alignment details from most call sites.
- Risks: getters cast directly into payload memory with no per-field length checks; callers must ensure endian correctness and valid alignment; nested cancel simply rewinds `tlv_size`, so any caller state derived from partially built payloads must be reset separately.
- Study notes: `tlv->len` includes header but not outer alignment padding; `rocker_tlv_total_size()` is what actually advances storage.

## `sources/bpf-next/drivers/net/ethernet/samsung/Kconfig`
- Purpose: build-time configuration entrypoint for Samsung Ethernet drivers.
- Important symbols/config: `NET_VENDOR_SAMSUNG` vendor menu and `SXGBE_ETH` tristate. `SXGBE_ETH` depends on MMIO/DMA support and optional PTP clock support, and selects `PHYLIB` and `CRC32`.
- Dependencies: standard Kconfig symbols only.
- Integration role: controls whether the `sxgbe/` subtree is built and exposed in kernel configuration.
- Risks: none in code, but `PTP_1588_CLOCK_OPTIONAL` means runtime PTP support paths need to handle absent clock capability elsewhere.
- Study notes: this file only gates compilation; it does not expose finer-grained feature flags for SXGBE internals.

## `sources/bpf-next/drivers/net/ethernet/samsung/Makefile`
- Purpose: top-level Samsung Ethernet make fragment.
- Important symbols/config: `obj-$(CONFIG_SXGBE_ETH) += sxgbe/`.
- Dependencies: `CONFIG_SXGBE_ETH` from Kconfig.
- Integration role: delegates build to the `sxgbe` subdirectory when enabled.
- Risks: none visible.
- Study notes: this subtree currently appears to contain a single driver family.

## `sources/bpf-next/drivers/net/ethernet/samsung/sxgbe/Makefile`
- Purpose: object composition for the Samsung SXGBE driver module.
- Important symbols/config: module target `samsung-sxgbe.o`; object list includes platform, main, descriptor, DMA, core, MTL, MDIO, and ethtool sources.
- Dependencies: `CONFIG_SXGBE_ETH`.
- Integration role: defines the internal linkage unit and reveals the driver’s main architectural pieces.
- Risks: `$(samsung-sxgbe-y)` extension point implies conditional extra objects may be appended elsewhere; not visible here.
- Study notes: this manifest is useful for identifying missing context files (`sxgbe_main.c`, `sxgbe_mtl.c`, `sxgbe_mdio.c`, `sxgbe_platform.c`) not present in the prompt.

## `sources/bpf-next/drivers/net/ethernet/samsung/sxgbe/sxgbe_common.h`
- Purpose: shared SXGBE driver contract header. It centralizes constants, statistics structures, hardware capability descriptions, queue/private-data layouts, and operation vtables.
- Important symbols: queue counts (`SXGBE_TX_QUEUES`, `SXGBE_RX_QUEUES`), RIWT/coalescing bounds, flow control flags, register-space dump bounds, `struct sxgbe_extra_stats`, `struct sxgbe_core_ops`, `struct sxgbe_dma_ops`, `struct sxgbe_mtl_ops`, queue structs, `struct sxgbe_hw_features`, and `struct sxgbe_priv_data`.
- Dependencies: Linux netdev/PHY/PTP/clock types plus other SXGBE headers for descriptor/DMA types.
- Integration role: acts as the internal ABI between main driver logic and backend blocks (`core`, `dma`, `desc`, `mtl`). `sxgbe_priv_data` is the central runtime object other source files consume.
- Risks: many packed bit/queue assumptions are encoded as macros rather than runtime-checked capabilities; `NETIF_F_HW_VLAN_ALL` broadens feature advertisement and must match actual hardware programming elsewhere.
- Study notes: start with `sxgbe_priv_data` and the ops tables; they define how the implementation is decomposed. The stats struct also maps directly into ethtool exposure.

## `sources/bpf-next/drivers/net/ethernet/samsung/sxgbe/sxgbe_core.c`
- Purpose: MAC/core-register operations implementation for SXGBE.
- Important symbols: `sxgbe_core_init()`, MAC address accessors, TX/RX enable toggles, EEE/LPI helpers, RX checksum toggles, RX queue enable/disable, and exported ops accessor `sxgbe_get_core_ops()`.
- Dependencies: `sxgbe_common.h` for the ops table and `sxgbe_reg.h` for register offsets/bit definitions.
- Integration role: provides the `sxgbe_core_ops` vtable consumed by higher-level driver code to initialize MAC state, manipulate link-speed/EEE modes, and control core RX/TX behavior.
- Risks: `sxgbe_core_enable_rxqueue()` / `sxgbe_core_disable_rxqueue()` clear a shifted mask but then OR an unshifted enable/disable value, which looks suspicious for per-queue programming; `dump_regs()` and `pmt()` are stubs, so advertised hooks may not do useful work.
- Study notes: this file is register programming only; look here when tracing how abstract ops in `sxgbe_priv_data->hw->mac` map to MMIO writes.

## `sources/bpf-next/drivers/net/ethernet/samsung/sxgbe/sxgbe_desc.c`
- Purpose: descriptor-format manipulation layer for SXGBE TX/RX normal and context descriptors.
- Important symbols: TX preparation helpers (`sxgbe_prepare_tx_desc`, `sxgbe_close_tx_desc`, checksum/TSO/VLAN/timestamp setters), RX ownership/status helpers (`sxgbe_get_rx_owner`, `sxgbe_rx_wbstatus`, `sxgbe_rx_ctxt_wbstatus`), and exported `desc_ops`.
- Dependencies: descriptor layouts in `sxgbe_desc.h`, DMA/error enums from `sxgbe_common.h`, and Linux checksum constants/logging.
- Integration role: isolates bitfield access to descriptor structures so the main TX/RX path can stay higher-level and use the ops table.
- Risks: extensive C bitfield usage means layout is compiler/endianness sensitive and must match hardware exactly; several invalid-type cases only log `pr_err()` and continue; `sxgbe_init_rx_desc()` ignores `mode` and `end` arguments.
- Study notes: `sxgbe_rx_wbstatus()` is the main semantic decoder for hardware RX completion status and directly feeds ethtool counters via `sxgbe_extra_stats`.

## `sources/bpf-next/drivers/net/ethernet/samsung/sxgbe/sxgbe_desc.h`
- Purpose: descriptor layout definitions and the descriptor-ops interface.
- Important symbols: `struct sxgbe_tx_norm_desc`, `struct sxgbe_rx_norm_desc`, TX/RX context descriptors, checksum insertion enum `tdes_csum_insertion`, and `struct sxgbe_desc_ops`.
- Dependencies: base integer types and `struct sxgbe_extra_stats` forward declaration.
- Integration role: defines the binary in-memory layout that DMA hardware reads/writes, and the abstract API implemented in `sxgbe_desc.c`.
- Risks: hardware ABI depends on these bitfield layouts being exact; comments indicate read-vs-writeback overlays, so misuse of the wrong union view could silently corrupt descriptors.
- Study notes: read alongside `sxgbe_desc.c`; the header explains which fields are read-format versus writeback-format and where context descriptors diverge from normal descriptors.

## `sources/bpf-next/drivers/net/ethernet/samsung/sxgbe/sxgbe_dma.c`
- Purpose: DMA-engine register operations for SXGBE channel/ring setup, start/stop control, interrupt decode, RX watchdog programming, and TSO enablement.
- Important symbols: `sxgbe_dma_init()`, `sxgbe_dma_channel_init()`, queue/channel start-stop helpers, `sxgbe_tx_dma_int_status()`, `sxgbe_rx_dma_int_status()`, `sxgbe_dma_rx_watchdog()`, and exported `sxgbe_dma_ops`.
- Dependencies: `sxgbe_reg.h` for register fields, `sxgbe_common.h` for stats/error enums, and `sxgbe_desc.h` for descriptor size.
- Integration role: this is the DMA backend used through `priv->hw->dma`; higher-level code should not touch ring/channel MMIO directly.
- Risks: `sxgbe_dma_channel_init()` appears to write the RX tail pointer value into `SXGBE_DMA_CHA_RXDESC_LADD_REG()` instead of a tail-pointer register, which is worth checking against the register map; interrupt-status handlers mix summary and cause handling assumptions that could miss combined conditions.
- Study notes: understand this file together with the descriptor header and whatever queue-management logic lives in `sxgbe_main.c`; the register writes here establish ring base, ring length, and enable interrupts.

## `sources/bpf-next/drivers/net/ethernet/samsung/sxgbe/sxgbe_dma.h`
- Purpose: declarations for the SXGBE DMA ops contract and related constants.
- Important symbols: PBL shift constants, `DEFAULT_DMA_PBL`, and `struct sxgbe_dma_ops`.
- Dependencies: DMA address type and `struct sxgbe_extra_stats`.
- Integration role: the shared interface between caller code and `sxgbe_dma.c`.
- Risks: the `cha_init` prototype names `t_rzie` while the implementation uses `t_rsize`; harmless at compile time but signals low polish; include guard ends with a mismatched comment `__SXGBE_CORE_H__`.
- Study notes: this header is thin; most useful detail is the expected operation surface the main driver relies on.

## `sources/bpf-next/drivers/net/ethernet/samsung/sxgbe/sxgbe_ethtool.c`
- Purpose: ethtool support for SXGBE, including stats, coalescing, RSS hash field configuration, register dumps, channel reporting, EEE control, and message level.
- Important symbols: `sxgbe_gstrings_stats[]` maps `sxgbe_extra_stats` into ethtool counters; `sxgbe_get/set_eee()`, `sxgbe_get/set_coalesce()`, `sxgbe_get/set_rxfh_fields()`, `sxgbe_get_regs()`, and `sxgbe_set_ethtool_ops()`.
- Dependencies: `sxgbe_common.h`, `sxgbe_reg.h`, `sxgbe_dma.h`, PHY and PTP helpers, and the clock framework for RIWT/usec conversion.
- Integration role: exposes driver/runtime capabilities to userspace diagnostics and tuning. It consumes fields from `sxgbe_priv_data` and issues hardware operations through the stored ops tables.
- Risks: coalescing conversion depends on `clk_get_rate(priv->sxgbe_clk)` and silently returns 0 if clock rate is unavailable; `set_rxfh_fields()` ORs new RSS mode bits into the existing control register, so changing flow types may accumulate stale enables rather than replace them.
- Study notes: the stats table is a direct reflection of `sxgbe_extra_stats`; this file is a good map of which internal counters the rest of the driver is expected to maintain.
