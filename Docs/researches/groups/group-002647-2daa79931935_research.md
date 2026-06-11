## `sources/bpf-next/drivers/net/ethernet/sfc/siena/mcdi_port.c`
- Purpose: thin Siena port lifecycle layer that binds MDIO-over-MCDI access, PHY probing, and MAC stats setup/teardown.
- Important symbols: `efx_mcdi_mdio_read()`, `efx_mcdi_mdio_write()`, `efx_siena_mcdi_mac_check_fault()`, `efx_siena_mcdi_port_probe()`, `efx_siena_mcdi_port_remove()`.
- Dependencies: `efx_siena_mcdi_rpc()` for firmware RPCs, `netdev_priv()` to recover `struct efx_nic`, and helpers from `mcdi_port_common.c` for PHY/stat handling.
- Integration role: `port_probe()` seeds `efx->mdio` callbacks and capability flags, then delegates to PHY probe and MAC stats allocation; `port_remove()` unwinds those pieces in reverse.
- Risks/study notes: MDIO helpers only validate returned MCDI status, not `outlen`; `mac_check_fault()` treats RPC failure as fault-present; probe initializes `mdio.mode_support` before `efx_siena_mcdi_phy_probe()` recalculates it from firmware PHY config.

## `sources/bpf-next/drivers/net/ethernet/sfc/siena/mcdi_port.h`
- Purpose: public Siena MCDI port interface for higher driver layers.
- Important symbols: prototypes for `efx_siena_mcdi_mac_check_fault()`, `efx_siena_mcdi_port_probe()`, `efx_siena_mcdi_port_remove()`.
- Dependencies: only `net_driver.h` for `struct efx_nic`.
- Integration role: small boundary header separating generic driver code from Siena port implementation.
- Risks/study notes: no state definitions here; actual behavior lives in `mcdi_port.c` and `mcdi_port_common.c`.

## `sources/bpf-next/drivers/net/ethernet/sfc/siena/mcdi_port_common.c`
- Purpose: main PHY/MAC control plane for Siena via MCDI: PHY discovery, link mode translation, FEC handling, diagnostics, module EEPROM access, MAC programming, MAC stats DMA, and link-change event decoding.
- Important symbols/configuration: `efx_mcdi_get_phy_cfg()`, `efx_siena_mcdi_phy_probe()/remove()/poll()`, `mcdi_to_ethtool_linkset()`, `ethtool_linkset_to_mcdi_cap()`, `ethtool_fec_caps_to_mcdi()`, `mcdi_fec_caps_to_ethtool()`, `efx_siena_mcdi_port_reconfigure()`, `efx_siena_mcdi_set_mac()`, `efx_siena_mcdi_mac_{start,stop,pull,init,fini}_stats()`, `efx_siena_mcdi_process_link_change()`.
- Dependencies: heavy use of MCDI command layouts from `mcdi_pcol.h`, ethtool link/FEC bitmaps, DMA buffer helpers from `nic.c`, and link helpers such as `efx_siena_link_status_changed()` / `efx_siena_link_set_wanted_fc()`.
- Integration role: this file is the operational core behind ethtool link settings, PHY liveness tests, loopback discovery, cable/BIST self-tests, module info reads, and runtime MAC/link reconfiguration.
- Risks: many ABI assumptions are enforced with `BUILD_BUG_ON()` against firmware enum values and loopback constants; FEC translation intentionally approximates ambiguous ethtool semantics; `get_module_eeprom()` fabricates zero-filled pages for missing QSFP pages; stats pull waits on a DMA generation slot with a fixed short retry loop; several RPC paths require minimum `outlen` and fail with `-EIO`/`-EOPNOTSUPP` if firmware is older.
- Study notes: good entry points are `efx_siena_mcdi_phy_probe()` for initialization flow, `efx_siena_mcdi_phy_set_link_ksettings()` for outbound configuration, and `efx_siena_mcdi_process_link_change()` for inbound async updates.

## `sources/bpf-next/drivers/net/ethernet/sfc/siena/mcdi_port_common.h`
- Purpose: shared declarations for Siena MCDI PHY/MAC control code.
- Important symbols: `struct efx_mcdi_phy_data` caches firmware PHY metadata (`flags`, `type`, `supported_cap`, `media`, `mmd_mask`, `forced_cap`, etc.), plus prototypes for PHY, FEC, module EEPROM, MAC, and reconfiguration helpers.
- Dependencies: `net_driver.h`, `mcdi.h`, and `mcdi_pcol.h`.
- Integration role: common contract between port code, ethtool plumbing, and other driver subsystems needing PHY/MAC services.
- Risks/study notes: `forced_cap` is the local cache for non-autoneg link programming, so callers must keep it consistent with `link_advertising` and `fec_config`.

## `sources/bpf-next/drivers/net/ethernet/sfc/siena/mtd.c`
- Purpose: adapts NIC-specific flash/NVRAM operations into Linux MTD partitions.
- Important symbols: `efx_mtd_erase()`, `efx_mtd_sync()`, `efx_siena_mtd_add()`, `efx_siena_mtd_remove()`, `efx_siena_mtd_rename()`, and `to_efx_mtd_partition()`.
- Dependencies: MTD core APIs (`mtd_device_register/unregister`), per-device callbacks in `efx->type` (`mtd_read/write/erase/sync/rename`), and `struct efx_mtd_partition` from `net_driver.h`.
- Integration role: initializes each partition’s `mtd_info`, registers it, tracks it in `efx->mtd_list`, and later unregisters/frees the partition array.
- Risks: unregister retry loop spins indefinitely on `-EBUSY` with `ssleep(1)` until success; removal assumes the allocated partition array starts at the first list entry and frees that base pointer after the list is drained.
- Study notes: the implementation is intentionally generic; actual media behavior is delegated entirely through the `efx_nic_type` MTD hooks.

## `sources/bpf-next/drivers/net/ethernet/sfc/siena/net_driver.h`
- Purpose: central driver ABI/header defining core constants, queue/channel/NIC state structures, filter/RFS/PTP/XDP integration points, and the large `struct efx_nic_type` callback table.
- Important symbols/configuration: `struct efx_nic`, `struct efx_channel`, `struct efx_tx_queue`, `struct efx_rx_queue`, `struct efx_nic_type`, `struct efx_mtd_partition`, `enum efx_phy_mode`, `struct efx_link_state`, feature/queue-size constants, and helper macros like `efx_for_each_channel`.
- Dependencies: broad kernel networking surface (`netdevice`, ethtool, MDIO, MTD, XDP, PCI, workqueues, timers, busy-poll).
- Integration role: this is the schema other Siena files program against; almost every source file here reads or writes `efx_nic` state and dispatches through `efx->type`.
- Risks: many fields carry locking/cacheline placement contracts only documented in comments; callback misuse can break IRQ, DMA, filter, MTD, or timestamping paths; enum/bit definitions like `EFX_FC_*` and queue type flags are shared semantic glue across subsystems.
- Study notes: start with `struct efx_nic` and `struct efx_nic_type`; most other headers/files are specializations of those contracts.

## `sources/bpf-next/drivers/net/ethernet/sfc/siena/nic.c`
- Purpose: shared low-level NIC utilities: coherent buffer allocation, interrupt hookup/teardown, register dump enumeration, and generic stats description/update helpers.
- Important symbols: `efx_siena_alloc_buffer()/free_buffer()`, `efx_siena_init_interrupt()/fini_interrupt()`, `efx_siena_get_regs_len()/get_regs()`, `efx_siena_describe_stats()`, `efx_siena_update_stats()`, `efx_siena_fix_nodesc_drop_stat()`.
- Dependencies: PCI DMA APIs, IRQ APIs, revision-specific register offsets/tables from `farch_regs.h`, and driver state in `net_driver.h`.
- Integration role: reusable infrastructure called by port stats, PTP sync buffers, register-dump ethtool paths, and startup/shutdown sequencing.
- Risks: register dump logic depends on revision-gated metadata tables and only supports steps `4/8/16/32`; stats conversion only supports DMA widths `16/32/64`; `fix_nodesc_drop_stat()` preserves monotonic user-visible drop counts by tracking “while down” deltas in driver state.
- Study notes: `efx_nic_regs`/`efx_nic_reg_tables` are effectively the hardware-visible dump manifest for supported Falcon/Siena/EF10 revisions in this subset.

## `sources/bpf-next/drivers/net/ethernet/sfc/siena/nic.h`
- Purpose: Siena/Falcon-specific declarations layered above generic NIC infrastructure.
- Important symbols: PHY type enum (`PHY_TYPE_*`), Siena MAC stat enum (`SIENA_STAT_*`), `struct siena_nic_data`, and prototypes for farch TX/RX/event/filter/interrupt/global-resource helpers.
- Dependencies: `nic_common.h` and `efx.h`.
- Integration role: provides Siena-specific state and function declarations consumed by other driver files and by the `efx_nic_type` implementation elsewhere.
- Risks: stat enum order is part of the implicit stats layout contract; PHY type constants are used in diagnostic branching such as SFT9001 cable tests.
- Study notes: use this header as the Siena-specific companion to `net_driver.h`/`nic_common.h`.

## `sources/bpf-next/drivers/net/ethernet/sfc/siena/nic_common.h`
- Purpose: common inline NIC helpers and shared declarations for event/descriptor access, generic probe/init wrappers, interrupt utilities, register/stats helpers, and TX empty/push heuristics.
- Important symbols: `efx_event()`, `efx_event_present()`, `efx_tx_desc()`, `efx_rx_desc()`, `efx_nic_tx_is_empty()`, `efx_nic_may_push_tx_desc()`, `efx_update_diff_stat()`, plus prototypes for interrupt, buffer, register, and stats helpers.
- Dependencies: `net_driver.h`, `efx_common.h`, `mcdi.h`, `ptp.h`.
- Integration role: small abstraction layer between generic code and `efx_nic_type` callbacks; many hot-path callers use these inlines instead of touching raw callbacks/register state directly.
- Risks: `efx_event_present()` relies on an all-ones clear convention and DMA ordering assumptions; `efx_nic_tx_is_empty()` is intentionally conservative and may return false negatives; `efx_nic_may_push_tx_desc()` clears `empty_read_count` as part of its decision.
- Study notes: these helpers explain several later fast-path decisions in RX/TX/PTP code.

## `sources/bpf-next/drivers/net/ethernet/sfc/siena/ptp.c`
- Purpose: full Precision Time Protocol implementation for Siena-class devices, covering MC-assisted timestamping, PHC registration, PTP packet classification, RX event matching, time synchronization, PPS handling, and optional MAC TX timestamp integration.
- Important symbols/configuration: `struct efx_ptp_data`, `efx_ptp_get_attributes()`, `efx_ptp_get_timestamp_corrections()`, `efx_ptp_enable()/disable()`, `efx_ptp_synchronize()`, `efx_siena_ptp_tx()`, `efx_siena_ptp_event()`, `efx_siena_time_sync_event()`, `__efx_siena_rx_skb_attach_timestamp()`, PHC ops `efx_phc_*`, and `efx_ptp_channel_type`.
- Dependencies: MCDI PTP commands, workqueues, `ptp_clock_kernel`, PPS helpers, filter insertion/removal, TX queue APIs, and `sync_events_state` fields on `struct efx_channel`.
- Integration role: owns the dedicated PTP extra channel when available, exposes ethtool/net_tstamp configuration, sends/receives timestamped traffic, and converts NIC time formats (seconds+nsecs, s27, quarter-nsecs) into kernel time.
- Risks: RX event queue is small (`MAX_RECEIVE_EVENTS = 8`) and unmatched packets/events expire after 10 ms; fragmented PTP MCDI events must arrive in strict sequence; synchronization quality depends on host timing windows and can be invalidated by host time adjustments; older firmware paths fall back to default formats/corrections; inline RX timestamping is only attached when sync events are in `SYNC_EVENTS_VALID`.
- Study notes: trace the control flow through `efx_ptp_probe()`, `efx_siena_ptp_change_mode()`, `efx_ptp_worker()`, and `__efx_siena_rx_skb_attach_timestamp()` to understand initialization, runtime work, and datapath attachment.

## `sources/bpf-next/drivers/net/ethernet/sfc/siena/ptp.h`
- Purpose: public PTP interface for Siena code.
- Important symbols: probe/deferred-channel hooks, timestamp config/info functions, TX/RX event entry points, stats functions, sync-event timestamp attach helper, and `efx_siena_ptp_nic_to_kernel_time()`.
- Dependencies: `linux/net_tstamp.h` and `net_driver.h`.
- Integration role: exposes the PTP subsystem to the rest of the driver while hiding `struct efx_ptp_data` internals.
- Risks/study notes: inline `efx_rx_skb_attach_timestamp()` is gated solely on `channel->sync_events_state == SYNC_EVENTS_VALID`, so callers rely on PTP code to maintain that state correctly.

## `sources/bpf-next/drivers/net/ethernet/sfc/siena/rx.c`
- Purpose: RX completion second stage: validate packet lengths, sync/recycle DMA-backed buffers, run XDP, construct SKBs or GRO frags, attach timestamps, and deliver packets upward.
- Important symbols/configuration: `efx_siena_rx_packet()`, `__efx_siena_rx_packet()`, `efx_rx_mk_skb()`, `efx_rx_deliver()`, `efx_do_xdp()`, `EFX_SKB_HEADERS`, `EFX_MAX_RX_PREFIX_SIZE`.
- Dependencies: `rx_common.*` for recycling/freeing/GRO helpers, XDP APIs, PTP attach helper from `ptp.h`, loopback self-test hooks, and networking stack SKB APIs.
- Integration role: bridges hardware RX descriptor completion into Linux packet delivery, with optional XDP fast path and PTP timestamp propagation.
- Risks: XDP is rejected for multi-fragment packets and those drops are counted as “bad”; `XDP_PASS` may shift the data pointer and must restore the saved RX prefix; overlength packets are marked discard and counted; header copy path allocates an SKB and can drop on memory pressure.
- Study notes: `efx_siena_rx_packet()` is the bookkeeping/DMA phase, while `__efx_siena_rx_packet()` is the payload-touching phase.

## `sources/bpf-next/drivers/net/ethernet/sfc/siena/rx_common.c`
- Purpose: shared RX queue management and filtering support: page recycle ring, descriptor refill, queue probe/init/fini/remove, GRO frag delivery, default RSS indirection, multicast/filter helpers, and accelerated RFS bookkeeping.
- Important symbols/configuration: module param `rx_refill_threshold`, recycle helpers `efx_reuse_page()` / `efx_siena_recycle_rx_pages()`, queue lifecycle functions, `efx_init_rx_buffers()`, `efx_siena_fast_push_rx_descriptors()`, `efx_siena_rx_packet_gro()`, `efx_siena_filter_spec_hash()/equal()`, and ARFS helpers under `CONFIG_RFS_ACCEL`.
- Dependencies: DMA/page APIs, `xdp_rxq_info`, filter callback table in `efx->type`, and queue sizing constants from headers.
- Integration role: owns RX memory provisioning and reclaim strategy, feeds descriptors to hardware, and provides the software side of filter/RFS features.
- Risks: recycle ring ownership is subtle and only the last buffer in a page may return the page to the ring; slow-fill fallback uses a timer and can leave the queue temporarily underfilled; filter hash/equality depend on struct tail layout from `outer_vid` onward; ARFS insertion is asynchronous and uses sentinel filter IDs to manage races/failures.
- Study notes: `efx_init_rx_buffers()` and `efx_siena_fast_push_rx_descriptors()` explain buffer geometry; the `CONFIG_RFS_ACCEL` block explains how NIC filter entries are tied back to kernel flow steering.

## `sources/bpf-next/drivers/net/ethernet/sfc/siena/rx_common.h`
- Purpose: RX common declarations, compile-time sizing constants, and small inline helpers.
- Important symbols: `EFX_RX_MAX_FRAGS`, `EFX_RECYCLE_RING_SIZE_10G`, `efx_rx_buf_va()`, `efx_rx_buf_hash()`, `efx_sync_rx_buffer()`, and prototypes for RX queue, refill, GRO, RSS, filter, and RFS helpers.
- Dependencies: expects `net_driver.h` types/macros and the RX implementation files.
- Integration role: shared interface between RX fast-path code and RX queue/filter management code.
- Risks/study notes: constants here are baked into queue-fill/recycle logic elsewhere, so changing them affects buffer geometry and descriptor assumptions across both `rx.c` and `rx_common.c`.
