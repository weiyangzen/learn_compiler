## `sources/bpf-next/drivers/net/ethernet/marvell/prestera/prestera_router_hw.c`
- Purpose: hardware-facing router state manager for Prestera. It owns virtual routers (`prestera_vr`), RIF entries, neighbor/nexthop-group caches, and FIB nodes, then programs corresponding HW objects through `prestera_hw_*` calls.
- Important symbols: three `rhashtable_params` tables for `fib_ht`, `nh_neigh_ht`, and `nexthop_group_ht`; `PRESTERA_NHGR_UNUSED`, `PRESTERA_NHGR_DROP`, and `PRESTERA_NH_ACTIVE_JIFFER_FILTER`; refcounted alloc/free pairs such as `prestera_vr_get/put`, `prestera_nexthop_group_get/put`, and explicit create/destroy for RIF/FIB entries.
- Dependencies: Linux list/rhashtable/refcount/jiffies APIs plus driver-local hardware entry points like `prestera_hw_vr_create`, `prestera_hw_rif_create`, `prestera_hw_nh_group_create`, `prestera_hw_nh_entries_set`, and `prestera_hw_lpm_add/del`.
- Integration role: bridges higher-level router objects to switch ASIC programming. `prestera_nh_neigh_set()` propagates neighbor updates into all attached nexthop groups, and FIB create/destroy attaches LPM programming to VR and nexthop-group lifetimes.
- Risks: `prestera_router_hw_init()` returns `0` even on hashtable init failure, which can mask partial-init failure; `prestera_rif_entry_find()` builds normalized key `lk` but compares original `k`, so key canonicalization is ineffective; most alloc/create failures return `NULL` instead of errno except some `ERR_PTR` paths, so callers must know which convention each API uses; HW cache anti-jitter logic intentionally serves stale nexthop-group activity for a time window.
- Study notes: the comment diagram at top is accurate to code structure: VR/RIF are ingress context, FIB is exit, and nexthop groups are shared egress objects keyed by up to `PRESTERA_NHGR_SIZE_MAX` neighbor cookies.

## `sources/bpf-next/drivers/net/ethernet/marvell/prestera/prestera_router_hw.h`
- Purpose: public data model and API for Prestera router HW state.
- Important symbols: `prestera_vr`, `prestera_rif_entry`, `prestera_ip_addr`, `prestera_nh_neigh_key/info`, `prestera_nexthop_group`, `prestera_fib_key/info/node`; `PRESTERA_NHGR_SIZE_MAX` fixes group fanout at 4; `enum prestera_fib_type` defines UC nexthop vs trap vs drop programming.
- Dependencies: relies on driver-private types declared elsewhere such as `struct prestera_switch`, `struct prestera_iface`, and hardware-facing `enum prestera_fib_type` consumers in the `.c` file.
- Integration role: this header is the contract between routing control logic and the HW backend. The nested key structs show what is used for deduplication and hashtable lookup.
- Risks: several comments note obsolete/ambiguous fields (`rif` cookie in neighbor key, nested key structs, `vr_node` in `prestera_fib_info` not used in visible code); mixed logical-vs-hardware identity in structures makes lifetime rules important.
- Study notes: `prestera_nh_neigh_key` deliberately uses `void *rif` as a cookie to separate ARP domains, not as a hardware handle.

## `sources/bpf-next/drivers/net/ethernet/marvell/prestera/prestera_rxtx.c`
- Purpose: SDMA-based RX/TX datapath for Prestera switch ports, including descriptor/ring management, NAPI receive polling, DSA tag handling, and transmit submission.
- Important symbols/configuration: `struct prestera_sdma_desc`; fixed queue sizes (`PRESTERA_SDMA_RX_QUEUE_NUM` = 8, RX/TX descriptors per queue = 1000, TX burst = 64); register offsets for RX/TX queue control; `prestera_sdma_rx_poll()`, `prestera_sdma_xmit()`, and `prestera_rxtx_process_skb()` are the main hot paths.
- Dependencies: DMA pool and DMA mapping APIs, NAPI/workqueue/spinlock infrastructure, Prestera HW register access (`prestera_write/read`, `prestera_hw_rxtx_init`, event registration), DSA parsing/building helpers, and devlink trap reporting.
- Integration role: `prestera_rxtx_switch_init()` brings up global SDMA resources per switch, `prestera_rxtx_port_init()` adjusts netdev headroom for DSA tags, and `prestera_rxtx_xmit()` adds/removes the Prestera DSA header around Ethernet frames.
- Risks: several init error paths rely on later `*_fini()` cleanup and assume partially initialized rings are safe; TX path always returns `NETDEV_TX_OK` and drops on resource exhaustion, so upper layers do not backpressure; RX fallback in `prestera_sdma_rx_skb_get()` copies data into a fresh skb on refill failure, which preserves packets but increases CPU cost; mapping address computation uses `map_addr + pa`, so correctness depends on HW-provided translation contract.
- Study notes: RX handling strips Ethernet header first, parses the DSA header from the pulled area, then rewrites the frame back into standard Ethernet layout before `eth_type_trans()`. TX uses a single shared ring protected by `tx_lock`, not per-port TX queues.

## `sources/bpf-next/drivers/net/ethernet/marvell/prestera/prestera_rxtx.h`
- Purpose: minimal external interface for the Prestera RX/TX subsystem.
- Important symbols: switch lifecycle APIs (`prestera_rxtx_switch_init/fini`), per-port init (`prestera_rxtx_port_init`), and TX entry (`prestera_rxtx_xmit`).
- Dependencies: only forward declarations for `prestera_switch`, `prestera_port`, and kernel `netdev_tx_t`.
- Integration role: separates datapath implementation from the rest of the driver and exposes only the entry points other modules need.
- Risks: no visible capability/configuration surface here; all tuning is hardcoded in the `.c` file.
- Study notes: absence of any per-port teardown API implies port-level RX/TX state is lightweight and switch-scoped resources dominate.

## `sources/bpf-next/drivers/net/ethernet/marvell/prestera/prestera_span.c`
- Purpose: manages SPAN/mirroring destination allocation and binding for Prestera flow rules.
- Important symbols: `struct prestera_span_entry` tracks destination port, reference count, and hardware SPAN ID; `prestera_span_get/put()` wraps `prestera_hw_span_get/release`; `prestera_span_rule_add/del()` binds/unbinds mirror state to a `prestera_flow_block_binding`.
- Dependencies: driver-local flow binding structure, switch object, list/refcount helpers, and hardware SPAN APIs.
- Integration role: deduplicates mirror destinations so multiple rules targeting the same destination port share one hardware SPAN ID until the last user releases it.
- Risks: `prestera_span_put()` returns a HW release error without deleting software state, so caller-visible failure can leave bindings still present; lookup is linear over a single list; there is no explicit locking in visible code, so serialization must come from callers.
- Study notes: the state model is simple: one global list per switch, keyed either by destination port or by SPAN ID depending on operation.

## `sources/bpf-next/drivers/net/ethernet/marvell/prestera/prestera_span.h`
- Purpose: header for SPAN subsystem lifecycle and rule operations.
- Important symbols: `PRESTERA_SPAN_INVALID_ID` sentinel and APIs for init/fini plus add/del rule.
- Dependencies: forward declarations for `prestera_port`, `prestera_switch`, and `prestera_flow_block_binding`; includes `pkt_cls.h` for classifier-related types used elsewhere.
- Integration role: exposes the mirror-control surface to flow/switchdev code without leaking implementation structs.
- Risks: `PRESTERA_SPAN_INVALID_ID` is `-1` while rule code stores it in `binding->span_id`; correctness depends on that field’s signedness/width in unseen code.
- Study notes: intentionally tiny surface; all reference management is internal to `prestera_span.c`.

## `sources/bpf-next/drivers/net/ethernet/marvell/prestera/prestera_switchdev.c`
- Purpose: switchdev/bridge/VLAN/MDB/FDB control-plane glue for Prestera. It mirrors Linux bridge and switchdev operations into Prestera hardware and maintains software bookkeeping for bridges, bridge ports, bridge VLAN membership, and MDB state.
- Important symbols/configuration: `prestera_switchdev`, `prestera_bridge`, `prestera_bridge_port`, `prestera_bridge_vlan`, `prestera_port_vlan`, and `prestera_br_mdb_entry`; ageing bounds (`PRESTERA_DEFAULT_AGEING_TIME_MS`, min/max); ordered workqueue `swdev_wq`; event handlers `prestera_switchdev_event()` and `prestera_switchdev_blk_event()`.
- Dependencies: switchdev notifiers, bridge helpers (`br_vlan_enabled`, `br_multicast_enabled`), networking core, Prestera hardware hooks for FDB/VLAN/STP/MDB/bridge operations, and flood-domain/MDB helpers defined elsewhere.
- Integration role: central policy layer for offload. It handles bridge join/leave, VLAN attach/detach, STP state changes, multicast-router semantics, MDB synchronization, and FDB learning/offload notifications between HW and kernel bridge state.
- Risks: large state machine with many coupled lists and refcounts; error unwinding is intricate around VLAN joins and MDB updates; one VLAN-aware bridge per switch is enforced in software; some paths use `WARN_ON()` and continue, which can hide consistency bugs; FDB notifier work copies `addr` dynamically and depends on careful lifetime handling.
- Study notes: two bridge modes are explicit. VLAN-aware bridges use per-port VLAN membership and STP per VID; VLAN-unaware bridges allocate a hardware `bridge_id` and use that as the effective VID for FDB/MDB programming. MDB logic also distinguishes “multicast enabled” from “mrouter exists”, enabling hardware MDB only when both are true.

## `sources/bpf-next/drivers/net/ethernet/marvell/prestera/prestera_switchdev.h`
- Purpose: public interface for Prestera switchdev and bridge-port attach/detach.
- Important symbols: switch-scoped init/fini and bridge join/leave APIs.
- Dependencies: external definitions for `struct prestera_switch`, `struct prestera_port`, `struct net_device`, `struct netlink_ext_ack`.
- Integration role: used by the broader Prestera driver to expose bridge membership transitions and initialize switchdev support.
- Risks: all policy detail is hidden in the `.c` file; callers must preserve correct bridge lifecycle ordering.
- Study notes: the surface area is intentionally narrow despite the large amount of internal state in `prestera_switchdev.c`.

## `sources/bpf-next/drivers/net/ethernet/marvell/pxa168_eth.c`
- Purpose: full platform Ethernet MAC driver for Marvell PXA168-class hardware, covering MMIO register programming, MDIO/PHY integration, descriptor rings, NAPI RX, TX, MAC address filtering, and platform/OF probe/remove.
- Important symbols/configuration: register map macros (`SMI`, `PORT_CONFIG`, `SDMA_CMD`, etc.), RX/TX descriptor structs, ring sizes (`NUM_RX_DESCS`, `NUM_TX_DESCS`), hash-table size (`HASH_ADDR_TABLE_SIZE`), and the private state `struct pxa168_eth_private`.
- Dependencies: platform driver framework, OF/clock/PHY/MDIO subsystems, DMA mapping/coherent allocation, NAPI/timers/workqueues, and `linux/pxa168_eth.h` platform data.
- Integration role: standalone netdev driver. `pxa168_eth_probe()` wires platform resources, optional platform-data or DT configuration, MDIO bus, MAC address discovery, NAPI, and netdev registration; open/stop manage IRQs, rings, and PHY start/stop.
- Risks: several `BUG_ON` uses in probe/open paths (`dev->irq < 0`, port number, TX descriptor allocation assumptions); TX path maps skb data without checking DMA mapping errors in `pxa168_eth_start_xmit()`; hash table implementation only supports the small 1/2KB mode and warns when chain sections overflow; suspend/resume are stubbed with `-ENOSYS`; `pxa168_eth_change_mtu()` restarts the interface and logs fatal reopen failure but still returns success.
- Study notes: RX hardware prepends two dummy bytes for IP alignment, so buffer sizing and `ETH_HW_IP_ALIGN` handling are deliberate. MAC filtering is entirely software-built in coherent memory via a custom nibble/bit-reversal hash function, then pointed to by `HTPR`.

## `sources/bpf-next/drivers/net/ethernet/marvell/skge.c`
- Purpose: large PCI Ethernet driver for SysKonnect/Marvell Yukon and Genesis adapters. It implements probe/remove, DMA ring setup, RX/TX datapath, PHY handling for multiple MAC/PHY families, ethtool support, debugfs, WOL, interrupt moderation, and suspend/resume/shutdown.
- Important symbols/configuration: driver identity `DRV_NAME`/`DRV_VERSION`; ring limits (`DEFAULT_TX_RING_SIZE`, `DEFAULT_RX_RING_SIZE`, max values); hardware/port abstractions in `struct skge_hw`/`struct skge_port` (from `skge.h`); split logic for Genesis vs Yukon chips (`is_genesis()`); ethtool ops, NAPI poll (`skge_poll()`), IRQ handler (`skge_intr()`), and bring-up/tear-down (`skge_up/down()`).
- Dependencies: PCI, DMA, NAPI, ethtool, MII/PHY-like register handling done manually, debugfs, DMI quirks, PM, and many hardware register definitions from `skge.h`.
- Integration role: full standalone netdev driver supporting one- or two-port adapters. Probe resets the ASIC, creates one netdev per port, registers them, and shares a board-level interrupt/tasklet/NAPI architecture across ports.
- Risks: complexity is high and split across multiple chip families; many hardware errata workarounds are encoded as magic register sequences; some paths still use `BUG_ON`; ring/DMA lifetime correctness depends on careful ownership transitions and memory barriers; PHY access is often polled with microsecond busy-waits; interrupt masking and NAPI scheduling are tightly coupled and easy to regress.
- Study notes: the file is best read in layers: board reset/probe, per-port bring-up (`skge_up`), RX/TX ring mechanics, PHY/MAC family-specific code (Genesis XMAC/Broadcom vs Yukon/Marvell PHY), then ethtool/PM/debug features. One important architectural split is that Genesis fiber boards poll for link-up with a timer, while most other variants rely on PHY interrupts routed through a tasklet.
