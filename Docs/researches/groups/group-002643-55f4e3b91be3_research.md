## `sources/bpf-next/drivers/net/ethernet/sfc/mcdi_pcol_mae.h`
- Purpose: tiny extension header for MCDI Match-Action Engine definitions not present in the main `mcdi_pcol.h`; it currently exposes only `MC_CMD_MAE_COUNTER_LIST_ALLOC_OUT_COUNTER_LIST_ID_NULL`.
- Important detail: the constant is a sentinel `0xffffffff` meaning “never a real counter”, used as an argument to `MC_CMD_MAE_ACTION_SET_ALLOC` even though the corresponding list-allocation API is noted as unreleased.
- Integration/risk/study: dependency surface is only the broader MCDI protocol headers; risk is semantic drift if firmware later changes the unreleased API contract. Study this as a protocol compatibility shim, not as logic-bearing code.

## `sources/bpf-next/drivers/net/ethernet/sfc/mcdi_port.c`
- Purpose: thin top-level MCDI port helpers. `efx_mcdi_phy_get_caps()` exposes cached PHY capabilities, `efx_mcdi_mac_check_fault()` queries `MC_CMD_GET_LINK`, and probe/remove wire together PHY probing plus MAC stats init/fini.
- Dependencies: relies on `efx_nic`, `efx_mcdi_rpc()`, `efx_mcdi_phy_probe/remove()`, and `efx_mcdi_mac_init_stats()/fini_stats()` from `mcdi_port_common.c`; compile-time `BUILD_BUG_ON()` checks ensure the expected MCDI request sizes.
- Integration/risk/study: this is glue between device lifecycle and the lower PHY/MAC implementation. Notable risk is `efx_mcdi_mac_check_fault()` treating RPC failure as fault-present, which is conservative but can blur transport errors vs real MAC faults.

## `sources/bpf-next/drivers/net/ethernet/sfc/mcdi_port.h`
- Purpose: public interface for the small port-layer entry points in `mcdi_port.c`.
- Important symbols: prototypes for capability readout, MAC fault check, and port probe/remove; depends only on `net_driver.h` for `struct efx_nic`.
- Integration/risk/study: this is a narrow boundary header; no policy or state, just exposes the port lifecycle hooks used elsewhere in the driver.

## `sources/bpf-next/drivers/net/ethernet/sfc/mcdi_port_common.c`
- Purpose: main MCDI PHY/MAC control implementation. It covers PHY config fetch, link-mode translation between MCDI and ethtool, loopback discovery, FEC conversion, module EEPROM access, BIST/self-test, MAC/MTU programming, MAC stats DMA setup, and link-change event decoding.
- Important symbols/configuration: `struct efx_mcdi_phy_data` is populated by `efx_mcdi_get_phy_cfg()`; `mcdi_to_ethtool_linkset()` and `ethtool_linkset_to_mcdi_cap()` encode protocol/ABI mapping; `ethtool_fec_caps_to_mcdi()` and `mcdi_fec_caps_to_ethtool()` define explicit FEC semantics; multiple `BUILD_BUG_ON()` blocks lock enum identity between driver loopback modes and firmware MCDI values.
- Dependencies/integration/risk/study: depends heavily on `mcdi.h`/`mcdi_pcol.h`, ethtool APIs, `efx_nic_alloc_buffer()`, and core link-state fields in `struct efx_nic`. Key risks are protocol-version assumptions (`GET_LINK_OUT_V2_LEN`, EEPROM page behaviors, supported cap bit meanings), lossy ethtool<->MCDI mappings, and error paths that silently fall back to partial state. Study this file as the port-control center of the driver.

## `sources/bpf-next/drivers/net/ethernet/sfc/mcdi_port_common.h`
- Purpose: shared declarations for the PHY/MAC control code.
- Important symbols: `struct efx_mcdi_phy_data` is the cached firmware PHY description and includes ABI-relevant fields such as `flags`, `supported_cap`, `media`, `revision`, and `forced_cap`; the header also exports all link/FEC/module/MAC/stat helper entry points.
- Integration/risk/study: layout matters because the `.c` code memcpy’s firmware payloads directly into fixed-size arrays (`name[20]`, `revision[20]`). This header is the main contract between port-management code and the rest of the driver.

## `sources/bpf-next/drivers/net/ethernet/sfc/mtd.c`
- Purpose: generic MTD partition wrapper for this NIC family. It adapts NIC-type-specific flash operations into Linux MTD registration, rename, sync, and teardown flows.
- Important symbols: `efx_mtd_add()` initialises each `struct efx_mtd_partition` with standard callbacks, `efx_mtd_remove_partition()` unregisters with retry on `-EBUSY`, and `efx_mtd_remove()` assumes list order matches the original allocation block so it can `kfree(parts)` once all nodes are removed.
- Dependencies/integration/risk/study: depends on function pointers in `efx->type` (`mtd_read/write/erase/sync/rename`). Main risk is lifecycle coupling: add/remove assumes partitions live in one contiguous allocation and that unregister eventually stops returning `-EBUSY`.

## `sources/bpf-next/drivers/net/ethernet/sfc/net_driver.h`
- Purpose: central public header for the sfc driver. It defines core constants, queue/channel/NIC data structures, feature flags, helper macros, and the large `struct efx_nic_type` vtable that binds hardware-specific implementations.
- Important symbols/configuration: `struct efx_nic` is the hub state object; `struct efx_tx_queue`, `efx_rx_queue`, and `efx_channel` are performance-sensitive queue layouts with cacheline placement annotations; `EFX_MAX_FRAME_LEN`, flow-control flags, PHY mode enums, and many inline helpers encode driver-wide semantics.
- Dependencies/integration/risk/study: nearly every file in this subset depends on it. It is ABI-relevant internally because field layout drives DMA/ring handling and callback contracts. Main study targets are `struct efx_nic_type` for architecture layering and the queue/channel structs for datapath ownership and locking expectations.

## `sources/bpf-next/drivers/net/ethernet/sfc/nic.c`
- Purpose: generic NIC utility code: coherent buffer allocation, interrupt hookup/teardown, register-dump support, and stats-buffer copying/conversion helpers.
- Important symbols: `efx_nic_init_interrupt()` switches between legacy and MSI/MSI-X flows and optionally sets up `rx_cpu_rmap`; `efx_nic_get_regs_len()/get_regs()` walk static register/register-table descriptors keyed by hardware revision; `efx_nic_copy_stats()` validates generation counters around DMA-updated stats.
- Dependencies/integration/risk/study: depends on the `efx_nic_type` IRQ and event callbacks plus architecture register definitions from `ef10_regs.h`. Risks include partial interrupt setup rollback complexity and register-table step assumptions (`4/16/32` only). Study this as common infrastructure reused by higher-level control and ethtool paths.

## `sources/bpf-next/drivers/net/ethernet/sfc/nic.h`
- Purpose: hardware-family-specific declarations layered above the generic NIC headers.
- Important symbols: PHY type enum, EF10 statistics enum (`EF10_STAT_*`), and `struct efx_ef10_nic_data`, which holds MCDI buffer state, VI/PIO allocation state, firmware capability/workaround flags, SR-IOV/VLAN/tunnel bookkeeping, and licensed-feature bits.
- Integration/risk/study: this header is the visible per-architecture extension point used by EF10/X4 code. It is layout-sensitive for any code casting `efx->nic_data` to `struct efx_ef10_nic_data`; study it to understand what generic code expects hardware-specific layers to cache.

## `sources/bpf-next/drivers/net/ethernet/sfc/nic_common.h`
- Purpose: common low-level NIC helpers and wrappers around the `efx_nic_type` operations.
- Important symbols/configuration: revision enum (`EFX_REV_HUNT_A0`, `EFX_REV_EF100`, `EFX_REV_X4`), event-presence detection using “all ones” cleared entries, queue descriptor accessors, TX empty/push heuristics, stats helper APIs, and interrupt/buffer function declarations.
- Integration/risk/study: this is the inline glue between generic callers and hardware ops. The most ABI-sensitive logic is the event validity rule and TX empty detection via `empty_read_count`; incorrect assumptions here would break datapath synchronisation.

## `sources/bpf-next/drivers/net/ethernet/sfc/ptp.c`
- Purpose: full PTP implementation for timestamping, PHC exposure, packet/event matching, synchronization between host and MC clocks, PTP filter management, and PTP-specific channel behavior.
- Important symbols/configuration: `struct efx_ptp_data` is the main state object; time-format conversion pairs (`efx_ptp_ns_to_s27`/`efx_ptp_s27_to_ktime_correction`, `efx_ptp_ns_to_s_qns`/`efx_ptp_s_qns_to_ktime_correction`) encode hardware timestamp ABI; `efx_ptp_enable/disable/synchronize()`, `efx_ptp_tx()`, `efx_ptp_rx()`, and `efx_time_sync_event()` are core integration points.
- Dependencies/integration/risk/study: depends on MCDI PTP opcodes, RX/TX queueing, filter insertion/removal helpers, Linux PTP clock APIs, and sync-event fields carried on event queues. Risks are high: multi-stage async state machines, event fragmentation rules, time-window validation heuristics, and dual transport paths (MC-transmit vs MAC TX timestamps). Study this file as a separate subsystem with its own queues, workqueues, and firmware protocol.

## `sources/bpf-next/drivers/net/ethernet/sfc/ptp.h`
- Purpose: public PTP interface for the rest of the driver.
- Important symbols: probe/remove, timestamp config getters/setters, TX classification/transmit entry points, event handlers, stats hooks, sync-event RX timestamp attach, datapath start/stop, and `efx_ptp_nic_to_kernel_time()`.
- Integration/risk/study: the inline `efx_rx_skb_attach_timestamp()` explicitly gates attachment on `SYNC_EVENTS_VALID`, showing the dependency on sync-event subscription state. This header is the main boundary between generic RX/TX paths and the PTP subsystem.

## `sources/bpf-next/drivers/net/ethernet/sfc/rx.c`
- Purpose: second-half RX packet handling from validated descriptors into SKBs, including XDP, GRO, checksum state, timestamp attachment, loopback-selftest diversion, and delivery to either generic receive or channel-type-specific handlers.
- Important symbols/configuration: `efx_rx_packet()` validates lengths/fragment counts, syncs DMA, and pipelines packet completion; `__efx_rx_packet()` performs payload-touching work; `efx_do_xdp()` runs XDP actions with page-backed buffers; `efx_rx_mk_skb()` builds header+frags SKBs.
- Dependencies/integration/risk/study: depends on `rx_common.*`, XDP helpers, PTP timestamp attachment, and channel callback `receive_skb`. Risks are fragment-count assumptions, prefix-length handling, XDP incompatibility with multi-frag RX, and subtle ownership transitions of pages/skbs.

## `sources/bpf-next/drivers/net/ethernet/sfc/rx_common.c`
- Purpose: shared RX queue infrastructure: descriptor refill, page recycling, queue probe/init/fini, XDP queue registration, GRO-frag delivery, RSS default setup, filter-spec comparison/hashing, and optional RFS acceleration plumbing.
- Important symbols/configuration: module param `rx_refill_threshold`; recycle-ring management via `efx_reuse_page()`/`efx_recycle_rx_pages()`; `efx_init_rx_buffers()` allocates and DMA-maps page batches while carving multiple buffers per page; `efx_fast_push_rx_descriptors()` is the main refill policy; RFS code uses `struct efx_arfs_rule` plus hash-table helpers behind `CONFIG_RFS_ACCEL`.
- Dependencies/integration/risk/study: depends on hardware RX callbacks (`rx_probe/init/write/remove`), DMA API, XDP core, ethtool RSS context storage, and filter operations from `efx_nic_type`. Risks are page lifetime/refcount correctness, refill starvation fallback, and RFS hash/filter consistency under concurrent expiry/insertion.

## `sources/bpf-next/drivers/net/ethernet/sfc/rx_common.h`
- Purpose: declarations and small RX helpers shared across RX implementation files.
- Important symbols: `efx_rx_buf_va()`, `efx_rx_buf_hash()`, refill/recycle/discard APIs, page-split configuration, GRO entry point, RSS context lookup, filter-spec helpers, and optional RFS interfaces.
- Integration/risk/study: this header exposes the RX buffer/page model and helper contracts consumed by both generic RX code and hardware-specific RX logic. The inline accessors are small but ABI-sensitive because they assume buffer metadata layout and prefix/hash offsets are already configured correctly.
