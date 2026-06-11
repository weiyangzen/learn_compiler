## `sources/bpf-next/drivers/net/ethernet/ti/icssm/icssm_prueth.c`
- Main ICSSM PRU Ethernet platform/netdev driver. It sets up PRUSS memory windows, programs shared/DRAM/OCMC queue layouts, boots PRU firmware via remoteproc, exposes one netdev per enabled DT port, and switches between dual-EMAC and switch firmware modes.
- Important symbols: `queue_infos`/`queue_descs` define the firmware-visible ring layout; `icssm_prueth_hostconfig()`, `icssm_prueth_mii_init()`, `icssm_prueth_emac_config()` program RAM/register state; `icssm_emac_ndo_open/stop/start_xmit/set_rx_mode()` are the data-path netdev ops; `icssm_prueth_probe()/remove()` own lifetime and DT parsing.
- Dependencies: Linux netdev/PHY/NAPI APIs, PRUSS/PRU remoteproc APIs, `regmap` access to `mii_rt`, shared-memory ABI from `icssm_switch.h`, multicast/VLAN offsets from `icssm_vlan_mcast_filter_mmap.h`, switch-mode helpers in `icssm_prueth_switch*.{c,h}`, and IEP/PTP helpers from `icss_iep.h` / `icssm_prueth_ptp.h`.
- Integration role: this file is the glue between Linux networking and TI PRU firmware. The queue offsets, MAC/port status writes, PRU constant-table programming, and PTP shared-memory initialization are all firmware ABI.
- Risks/study notes: queue math and buffer-descriptor pointer updates are tightly coupled to firmware constants; `icssm_parse_packet_info()` never fills the `shadow` field even though the struct has one; TX backpressure uses an hrtimer retry instead of completion signaling; link adjustment always applies `TX_CLK_DELAY_100M`, so speed-specific tuning appears limited in the visible code.

## `sources/bpf-next/drivers/net/ethernet/ti/icssm/icssm_prueth.h`
- Shared driver header defining the core software model: firmware modes (`enum pruss_ethtype`), ports/MACs/memory regions, queue metadata, per-port state (`struct prueth_emac`), and device-global state (`struct prueth`).
- Important symbols: `PRUETH_IS_EMAC()` / `PRUETH_IS_SWITCH()` gate many mode-specific paths; `struct prueth_queue_desc` and `struct prueth_queue_info` mirror firmware queue metadata; `struct prueth_private_data` carries SoC-specific firmware names and switch capability.
- Dependencies: pulls in `icssm_switch.h` for queue/memory constants, `icssm_prueth_ptp.h` for PTP offsets, and `icssm_prueth_fdb_tbl.h` for switch FDB types.
- Integration role: ABI bridge between `.c` files in this subset. Most other files consume these types, especially `prueth`, `prueth_emac`, queue descriptors, and firmware mode enums.
- Risks/study notes: `eth_type` is an untyped `unsigned int` inside `struct prueth` rather than an `enum`; queue/descriptor structs are implicitly packed by field layout, so firmware-facing size/alignment assumptions matter.

## `sources/bpf-next/drivers/net/ethernet/ti/icssm/icssm_prueth_fdb_tbl.h`
- Defines the memory-mapped forwarding database layout used in switch mode: index buckets, MAC entries, STP state bytes, flood flags, and a simple host/PRU lock area.
- Important symbols: `struct fdb_index_tbl_entry`, `struct fdb_mac_tbl_entry`, and `struct fdb_tbl` describe the firmware-visible table organization in shared RAM.
- Dependencies: uses constants from `icssm_prueth.h` / `icssm_switch.h` such as `FDB_*_MAX_ENTRIES` and Ethernet sizes.
- Integration role: consumed by `icssm_prueth_switch.c` and `icssm_switchdev.c` to interpret shared RAM as a hash-indexed FDB owned jointly by Linux and PRU firmware.
- Risks/study notes: bitfields in `fdb_mac_tbl_entry` and `fdb_flood_config` are compiler-layout-sensitive in pure C terms, but here Linux only accesses them through the same build; the real ABI-critical part is the total struct size comments.

## `sources/bpf-next/drivers/net/ethernet/ti/icssm/icssm_prueth_ptp.h`
- Pure offset/ABI header for PRU shared-memory PTP state. It names RX/TX timestamp slots, control bytes, sync-generation fields, and small helper functions to compute per-port/per-event offsets.
- Important symbols: the `TIMESYNC_*`, `TX_*_TIMESTAMP_OFFSET_*`, and `PRUETH_PTP_TS_*` constants; `icssm_prueth_tx_ts_offs_get()` and `icssm_prueth_tx_ts_notify_offs_get()` encode the offset pattern.
- Dependencies: generic kernel macros like `BIT()`, otherwise this is self-contained.
- Integration role: `icssm_prueth.c` uses these offsets to initialize shared RAM for firmware-managed PTP behavior; other timestamping code outside the prompt likely reads/writes the same region.
- Risks/study notes: entirely firmware-ABI-coupled. Any offset drift between driver and PRU firmware would silently corrupt timestamp/control state.

## `sources/bpf-next/drivers/net/ethernet/ti/icssm/icssm_prueth_switch.c`
- Switch-mode support layer. It defines switch-specific queue layouts, shared-RAM FDB management, asynchronous learning/purge work, switch-mode host/port queue configuration, and dual-PRU boot/shutdown helpers.
- Important symbols: `sw_queue_infos` and `rx_queue_infos` are the switch-mode queue maps; `icssm_prueth_sw_fdb_*` functions implement search/insert/delete/move/update in the shared-memory FDB; `icssm_prueth_sw_hostconfig()` and `icssm_prueth_sw_port_config()` program firmware tables.
- Dependencies: depends on `icssm_prueth.h`, `icssm_prueth_fdb_tbl.h`, shared-memory constants from `icssm_switch.h`, and remoteproc APIs for booting both PRUs.
- Integration role: called from `icssm_prueth.c` when the device is in switch mode, and from `icssm_switchdev.c` for bridge/FDB/STP-triggered control-plane updates.
- Risks/study notes: the FDB algorithms are array-compaction logic over MMIO-backed storage, so ordering/index consistency is easy to break; `icssm_prueth_sw_do_purge_fdb()` clears dynamic entries in place without compacting the table or updating bucket indices, which looks fragile; `is_static` is accepted by delete helpers but not used in visible code.

## `sources/bpf-next/drivers/net/ethernet/ti/icssm/icssm_prueth_switch.h`
- Public switch-mode interface for the ICSSM driver subset.
- Important symbols: declarations for STP state setters/getters, FDB init/add/del/learn/purge helpers, switch-mode queue table `sw_queue_infos`, host/port configuration, PRU boot/shutdown, and switchdev notifier registration.
- Dependencies: includes `icssm_prueth.h`, `icssm_prueth_fdb_tbl.h`, and `icssm_switchdev.h`.
- Integration role: separates the switch-specific implementation from the common PRU Ethernet core.
- Risks/study notes: this header exposes firmware-layout-dependent queue metadata (`sw_queue_infos`) directly, so users must stay aligned with `NUM_QUEUES`/offset definitions.

## `sources/bpf-next/drivers/net/ethernet/ti/icssm/icssm_switch.h`
- Central firmware ABI/map header for ICSSM queueing, buffer descriptors, shared SRAM/DRAM/OCMC offsets, queue sizes, and switch/FDB layout.
- Important symbols: descriptor bit masks like `PRUETH_BD_*`, queue geometry (`QUEUE_*_SIZE`, `HOST_QUEUE_*_SIZE`, `NUM_QUEUES`), and the large family of `P0_/P1_/P2_...` offset macros that all runtime code uses.
- Dependencies: this file is mostly standalone but its FDB size macros reference struct sizes declared elsewhere.
- Integration role: every ICSSM data-path file depends on these constants to talk to PRU firmware correctly. `icssm_prueth.c` parses packet descriptors with these masks; switch code maps FDB regions with the FDB offsets.
- Risks/study notes: this is the highest ABI-sensitivity file in the subset. The comment explicitly says memory parameters must not change without firmware changes; descriptor bit semantics and offset math are the contract.

## `sources/bpf-next/drivers/net/ethernet/ti/icssm/icssm_switchdev.c`
- Linux switchdev/bridge integration for ICSSM switch mode. It handles STP state changes, user FDB add/del requests, MDB programming for multicast, and asynchronous workqueue execution under RTNL.
- Important symbols: `icssm_prueth_sw_attr_set()` applies `SWITCHDEV_ATTR_ID_PORT_STP_STATE`; `icssm_prueth_sw_switchdev_event()` handles notifier events and queues work; `icssm_prueth_switchdev_obj_add/del()` update multicast filter bins; `icssm_prueth_sw_register_notifiers()` wires the notifier blocks.
- Dependencies: Linux switchdev notifier APIs, `icssm_prueth_switch.c` FDB helpers, multicast hash/filter helpers from `icssm_prueth.c`, and the FDB table abstraction.
- Integration role: this is the control-plane path that turns Linux bridge/switchdev operations into PRU shared-memory FDB and multicast-filter updates.
- Risks/study notes: FDB offload logic is MAC-centric in visible code; VLAN IDs are logged/carried in switchdev structures but no VID-specific hardware programming is visible here. MDB deletion only suppresses bin clearing when another bridge MC address hashes to the same bin, so hash collisions directly affect correctness.

## `sources/bpf-next/drivers/net/ethernet/ti/icssm/icssm_switchdev.h`
- Small declaration header for switchdev notifier registration and ICSSM port-device eligibility checks.
- Important symbols: `icssm_prueth_sw_register_notifiers()`, `icssm_prueth_sw_unregister_notifiers()`, and `icssm_prueth_sw_port_dev_check()`.
- Dependencies: only `icssm_prueth.h`.
- Integration role: lets the common driver and switch support code call into switchdev integration without circular inclusion.
- Risks/study notes: minimal logic here; the real behavior is in `icssm_switchdev.c`.

## `sources/bpf-next/drivers/net/ethernet/ti/icssm/icssm_vlan_mcast_filter_mmap.h`
- Firmware memory-map constants for multicast and VLAN filtering areas in PRU DRAM/SRAM.
- Important symbols: multicast control/mask/table offsets such as `ICSS_EMAC_FW_MULTICAST_FILTER_*`, VLAN filter offsets such as `ICSS_EMAC_FW_VLAN_FLTR_TBL_BASE_ADDR`, and enable-bit definitions for host-accept policy.
- Dependencies: self-contained.
- Integration role: `icssm_prueth.c` and `icssm_switchdev.c` use these offsets to enable/disable multicast filtering, upload hash masks, and update allow/disallow bins.
- Risks/study notes: another firmware ABI header. The driver code shown uses multicast fields heavily but does not use the VLAN filter offsets in this subset, so those are latent/shared definitions.

## `sources/bpf-next/drivers/net/ethernet/ti/k3-cppi-desc-pool.c`
- Generic TI K3 CPPI5 descriptor-pool utility: creates a coherent DMA-backed descriptor arena, fronts it with `gen_pool`, and provides CPU/DMA address translation plus sideband `desc_info` storage.
- Important symbols: `struct k3_cppi_desc_pool`, `k3_cppi_desc_pool_create_name()`, `k3_cppi_desc_pool_alloc()/free()`, `k3_cppi_desc_pool_virt2dma()/dma2virt()`, and per-descriptor info accessors.
- Dependencies: `dma_alloc_coherent()`, `gen_pool`, kernel memory allocators, and the companion header.
- Integration role: reusable infrastructure for TI Ethernet/DMA drivers that need fixed-size descriptor allocation from a DMA-coherent pool.
- Risks/study notes: descriptor size is rounded up to a power of two, which callers must account for; `desc_info_set()` / `desc_info()` do no bounds checking; the allocator does not zero descriptors on allocation/free, so callers must initialize contents explicitly.

## `sources/bpf-next/drivers/net/ethernet/ti/k3-cppi-desc-pool.h`
- Public API header for the CPPI5 descriptor pool helper.
- Important symbols: opaque `struct k3_cppi_desc_pool`, creation/destruction, alloc/free, DMA/CPU translation, capacity/query helpers, and descriptor-sideband info accessors.
- Dependencies: generic kernel `device.h` / `types.h`.
- Integration role: narrow exported interface used by other TI K3 drivers instead of exposing `gen_pool`/DMA details directly.
- Risks/study notes: the API exposes descriptor indices for `desc_info` but does not define a helper to derive indices from descriptor pointers, so callers need their own consistent indexing scheme.

## `sources/bpf-next/drivers/net/ethernet/ti/netcp.h`
- Core public header for Keystone NETCP. It defines the interface object, module/plugin API, packet metadata passed through TX/RX hooks, address bookkeeping, TX pipes, and helper routines for PS data.
- Important symbols: `struct netcp_intf`, `struct netcp_module`, `struct netcp_packet`, `struct netcp_tx_pipe`, hook registration APIs, and `netcp_push_psdata()` / `netcp_align_psdata()`.
- Dependencies: netdev, TI Navigator DMA (`knav_dma`), and 64-bit stats helpers.
- Integration role: `netcp_core.c` implements the infrastructure declared here; external NETCP feature modules plug in through the `netcp_module` callbacks and hook APIs.
- Risks/study notes: `netcp_align_psdata()` returns the current misalignment remainder rather than obvious “bytes to add,” so callers need to interpret it carefully; `struct netcp_packet` mixes host-endian and device-endian views of PS data by contract.

## `sources/bpf-next/drivers/net/ethernet/ti/netcp_core.c`
- Keystone NETCP core driver. It owns platform probing, DT-driven interface creation, module registration/probing/attach/release, Navigator queue/DMA resource setup, NAPI RX/TX completion handling, TX/RX hook execution, address/VLAN propagation, and netdev ops.
- Important symbols: `netcp_module_probe()` and the global `netcp_modules` registry implement the plugin architecture; `netcp_setup_navigator_resources()` wires queues/pools/channels; `netcp_process_one_rx_packet()` and `netcp_tx_submit_skb()` are the main data path; `netcp_ndo_open/stop/start_xmit()` expose the netdev contract.
- Dependencies: TI QMSS/Navigator DMA APIs (`knav_queue_*`, `knav_pool_*`, `knav_dma_*`), DT helpers, runtime PM, and callbacks defined by `struct netcp_module`.
- Integration role: this is the reusable fabric under Keystone NETCP Ethernet modules. Modules provide protocol/hardware-specific behavior; the core handles packet movement, netdev registration, and module orchestration.
- Risks/study notes: the code repeatedly stores pointers in 32-bit descriptor SW data fields, and comments explicitly say this will not work on 64-bit machines; `netcp_process_one_rx_packet()` initializes `pkt_sz` to 0 and never populates it from the descriptor before comparing it to accumulated fragment size, so the length check is ineffective; `netcp_ndo_start_xmit()` returns negative errno values on some failures even though `ndo_start_xmit` is a `netdev_tx_t`, which is an API-shape hazard.
