## `sources/bpf-next/drivers/net/ethernet/microchip/lan743x_ptp.c`
- Purpose and symbols: LAN743x PTP/1588 implementation for the PCI Ethernet driver: clock read/set/step/adjfine, GPIO/PTP pin muxing, PEROUT/EXTTS, TX/RX timestamp plumbing, ISR/aux worker, and `hwtstamp_{get,set}`. Key state flows through `struct lan743x_ptp`, `struct lan743x_gpio`, `ptp_clock_info`, CSR helpers from `lan743x_main.h`, and adapter split paths for legacy devices vs `is_pci11x1x`.
- Integration, risks, study notes: tightly coupled to Linux PTP core, skb timestamp APIs, and LAN743x register programming. Notable constraints are queue depth `LAN743X_PTP_NUMBER_OF_TX_TIMESTAMPS == 4`, only 2 event channels, limited pulse widths, and EXTS only on PCI11x1x. Visible risk areas: manual queue accounting across `pending_tx_timestamps`/queue sizes, `settime64` lacks an explicit `tv_nsec < 1e9` check, and several operations depend on callers honoring the request/unrequest timestamp contract.

## `sources/bpf-next/drivers/net/ethernet/microchip/lan743x_ptp.h`
- Purpose and symbols: declares PTP/GPIO limits and state for LAN743x: GPIO counts, event channel counts, EXTS/PEROUT sizing, timeout, ISR/open/close/hwtstamp entry points, and runtime structs `lan743x_gpio`, `lan743x_ptp_perout`, `lan743x_extts`, `lan743x_ptp`.
- Integration, risks, study notes: this header defines the concurrency model (`command_lock`, `tx_ts_lock`) and the fixed timestamp queue ABI used by the `.c` file. Study the queue fields and perout/extts arrays first; they explain most of the behavior and resource limits visible in `lan743x_ptp.c`.

## `sources/bpf-next/drivers/net/ethernet/microchip/lan865x/Kconfig`
- Purpose and symbols: introduces `CONFIG_LAN865X` as a tristate SPI driver option for LAN8650/1 10BASE-T1S MACPHY parts; it `select`s `OA_TC6` and builds module `lan865x`.
- Integration, risks, study notes: build dependency is minimal and clearly ties the driver to the OPEN Alliance TC6 transport layer. No runtime logic here; the main study value is that the driver assumes SPI + OA-TC6 infrastructure is present.

## `sources/bpf-next/drivers/net/ethernet/microchip/lan865x/Makefile`
- Purpose and symbols: single-object build rule, `obj-$(CONFIG_LAN865X) += lan865x.o`.
- Integration, risks, study notes: confirms the driver is intentionally compact and self-contained in one source file, with OA-TC6 providing most transport functionality.

## `sources/bpf-next/drivers/net/ethernet/microchip/lan865x/lan865x.c`
- Purpose and symbols: SPI netdev driver for LAN865x using `oa_tc6`; handles MAC address programming, multicast hash filter setup, simple open/close TX enablement, ethtool link settings via PHY helpers, probe/remove, DT/SPI IDs, and chip-specific init such as TSU timer increment and zero-align receive frame enable.
- Integration, risks, study notes: depends heavily on OA-TC6 register and data-path helpers and the generic PHY/netdev stack. The multicast path is deferred via workqueue (`multicast_work`). Visible concerns: no explicit PHY hookup is shown in this file, MAC address change path is careful about partial register-write rollback, and probe bakes in board-note/errata behavior from comments rather than a runtime capability check.

## `sources/bpf-next/drivers/net/ethernet/microchip/lan966x/Kconfig`
- Purpose and symbols: exposes `CONFIG_LAN966X_SWITCH` and optional `CONFIG_LAN966X_DCB`; requires MMIO, OF, switchdev, optional PTP clock support, and selects `PHYLINK`, `PAGE_POOL`, `VCAP`, `FDMA`.
- Integration, risks, study notes: this is the feature gate for the switch driver’s large subsystem surface. `LAN966X_DCB` defaults on, so DCB behavior in the codebase should be treated as part of the normal build, not an edge path.

## `sources/bpf-next/drivers/net/ethernet/microchip/lan966x/Makefile`
- Purpose and symbols: links the switch driver from many component objects, conditionally adding `lan966x_dcb.o` and `lan966x_vcap_debugfs.o`, and injects include paths for shared `vcap` and `fdma` headers.
- Integration, risks, study notes: the object list is a good high-level architecture map: main datapath, switchdev/FDB/MDB/VLAN, QoS schedulers, PTP, FDMA, XDP, VCAP, mirroring, policing, and LAG are separate translation units.

## `sources/bpf-next/drivers/net/ethernet/microchip/lan966x/lan966x_cbs.c`
- Purpose and symbols: implements CBS offload add/delete via scheduler element registers; computes `cir` and `cbs` from `tc_cbs_qopt_offload`, maps queue to `SE_IDX_QUEUE + port * NUM_PRIO_QUEUES + queue`, and toggles AVB/frame mode in `QSYS_SE_CFG`.
- Integration, risks, study notes: depends on TC offload API and hardware register macros. Validation is strict and only accepts sane slopes/credits. Watch the unit conversions: idle slope becomes 100 kbps units and burst becomes 4 KB units, so precision is intentionally coarse.

## `sources/bpf-next/drivers/net/ethernet/microchip/lan966x/lan966x_dcb.c`
- Purpose and symbols: DCBNL support for app priority and rewrite mappings, plus apptrust policy selection between DSCP/PCP combinations. Core helpers are `lan966x_dcb_app_update`, `lan966x_dcb_ieee_{setapp,delapp}`, `lan966x_dcb_{setrewr,delrewr}`, and `lan966x_dcb_init`.
- Integration, risks, study notes: ties Linux DCB state into `lan966x_port_qos_set` and treats DSCP mappings as global by replicating them across ports. Visible limitation: only a small fixed apptrust policy set is supported, and policy matching is order-sensitive by design.

## `sources/bpf-next/drivers/net/ethernet/microchip/lan966x/lan966x_ethtool.c`
- Purpose and symbols: ethtool/statistics implementation. It defines the hardware counter layout, periodically snapshots 32-bit counters into 64-bit software accumulators, exposes stats strings/counts, maps counters into standard MAC/RMON structs, and advertises timestamping capabilities.
- Integration, risks, study notes: depends on per-port switch stats, phylink, and PTP clock presence. Two visible suspicious mappings stand out: `FrameCheckSequenceErrors` sums `SYS_COUNT_RX_CRC` twice instead of using the PMAC CRC counter, and RMON hist bucket 6 reuses the 1024-1526 counters instead of jumbo counters for both RX and TX.

## `sources/bpf-next/drivers/net/ethernet/microchip/lan966x/lan966x_ets.c`
- Purpose and symbols: ETS/DWRR offload for port scheduler elements. `lan966x_ets_hw_cost` derives hardware cost from relative weights, and add/delete program `QSYS_SE_DWRR_CFG` and `QSYS_SE_CFG`.
- Integration, risks, study notes: expects exactly `NUM_PRIO_QUEUES` bands and a very specific `priomap` ordering (`7 - i`), so it is not a generic ETS implementation. Study the priority ordering rule first; it explains most validation failures.

## `sources/bpf-next/drivers/net/ethernet/microchip/lan966x/lan966x_fdb.c`
- Purpose and symbols: software shadow and asynchronous handling for switchdev FDB notifications across front ports, bridge masters, and LAG masters. It maintains refcounted `(MAC, VID)` entries, programs CPU-copy state via `lan966x_mac_*`, and uses an ordered workqueue to serialize deferred updates.
- Integration, risks, study notes: bridges the generic switchdev notifier model to LAN966x MAC-table helpers and VLAN CPU-membership logic. Visible risk: `lan966x->fdb_entries` has no explicit lock in this file; notifier updates are ordered, but direct readers/writers like `lan966x_fdb_write_entries` and `erase_entries` rely on higher-level serialization not shown here.

## `sources/bpf-next/drivers/net/ethernet/microchip/lan966x/lan966x_fdma.c`
- Purpose and symbols: FDMA-based RX/TX datapath with page-pool backed RX, NAPI polling, XDP integration, DMA descriptor callbacks, MTU-driven reload, and IRQ handling. Core paths are `lan966x_fdma_napi_poll`, `lan966x_fdma_xmit`, `lan966x_fdma_xmit_xdpf`, and the RX/TX alloc/start/disable/reload helpers.
- Integration, risks, study notes: this is the high-performance CPU-port path and depends on FDMA API, page_pool, XDP, PTP timestamp release hooks, and switch IFH parsing. The reload/change-MTU path is complex and worth reading carefully. Visible risk areas are descriptor/page lifecycle correctness, mixed skb/XDP/PTP TX completion handling, and error recovery during reload.

## `sources/bpf-next/drivers/net/ethernet/microchip/lan966x/lan966x_goto.c`
- Purpose and symbols: tiny wrapper around `vcap_enable_lookups` for tc flower “goto chain” behavior, with add/delete helpers translating VCAP-specific errors into extack messages.
- Integration, risks, study notes: fully dependent on VCAP client API; the value is mostly policy/error translation. It is a good entry point for understanding how tc chain semantics are mapped onto switch lookup stages.

## `sources/bpf-next/drivers/net/ethernet/microchip/lan966x/lan966x_ifh.h`
- Purpose and symbols: defines the 7-word IFH injection/extraction header bit positions and widths, including timestamp, bypass, rewrite command, DSCP/priority metadata, source/destination ports, and protocol-specific fields.
- Integration, risks, study notes: this header is the binary contract for manual CPU-port injection/extraction and FDMA frame wrapping. Study it alongside `lan966x_ifh_set*`/`lan966x_ifh_get*` in `lan966x_main.c`; those helpers are the executable encoding/decoding layer.

## `sources/bpf-next/drivers/net/ethernet/microchip/lan966x/lan966x_lag.c`
- Purpose and symbols: offload support for bonding/LAG. It computes bond masks, updates logical port IDs and aggregation PGIDs, handles join/leave, validates hash mode consistency, tracks active lower ports, and proxies bridge upper/lower notifier actions to member ports.
- Integration, risks, study notes: depends on switchdev, bonding notifier data, MAC-table migration helpers, and PGID programming. The aggregation PGID algorithm uses “first physical port” as LAG identity, so studying `lan966x_lag_first_port` and `lan966x_lag_get_mask` is key to understanding all replacement/removal behavior.

## `sources/bpf-next/drivers/net/ethernet/microchip/lan966x/lan966x_mac.c`
- Purpose and symbols: hardware MAC table programming and software shadowing. It covers learn/forget/read/init commands, aging config, CPU-learn helpers, offloaded FDB shadow entries, LAG-related entry migration, and ANA interrupt-driven sync of aged/new entries back to switchdev.
- Integration, risks, study notes: central dependency for bridge/FDB/MDB/LAG code. Visible concerns: some operations poll hardware under `mac_lock`, and `lan966x_mac_lookup` returns either a negative error or a boolean-valid bit, so callers using it as truthy/falsy may conflate failure with “entry exists”.

## `sources/bpf-next/drivers/net/ethernet/microchip/lan966x/lan966x_main.c`
- Purpose and symbols: top-level platform driver and core datapath glue. It maps register targets, resets/initializes the switch, creates per-port netdevs/phylinks, handles CPU-port manual TX/RX, IFH encoding/decoding, hooks IRQs (xtr/ana/ptp/fdma), wires PTP/FDMA/VCAP/DCB/FDB/MDB subsystems, and owns probe/remove sequencing.
- Integration, risks, study notes: this is the integration spine for the whole LAN966x driver. Visible issues worth studying: `ndo_set_mac_address` does not call `eth_prepare_mac_addr_change`, PTP timestamp request/release is split across several TX paths, and cleanup/probe ordering is intricate because ports, IRQs, workqueues, FDMA, PTP, and VCAP all interact.

## `sources/bpf-next/drivers/net/ethernet/microchip/lan966x/lan966x_main.h`
- Purpose and symbols: primary internal ABI for LAN966x. It defines hardware constants, port/queue/PGID geometry, IFH/PTP/FDMA constants, all core structs (`lan966x`, `lan966x_port`, RX/TX state, PTP PHCs, QoS state), subsystem prototypes, and register access wrappers `lan_rd/lan_wr/lan_rmw`.
- Integration, risks, study notes: nearly every compilation unit depends on this header. It is the fastest way to understand object ownership and cross-subsystem touch points. The inline register helpers only `WARN_ON` bad indices, so misuse is caught weakly at runtime rather than type-safe at compile time.

## `sources/bpf-next/drivers/net/ethernet/microchip/lan966x/lan966x_mdb.c`
- Purpose and symbols: MDB and multicast offload state for bridge entries. It distinguishes IPv4/IPv6 multicast MAC entries from L2 multicast, manages reusable PGID entries for L2 fanout, updates CPU-copy behavior based on VLAN membership, and supports clear/restore/write/erase flows.
- Integration, risks, study notes: depends on switchdev MDB objects, MAC-table helpers, VLAN CPU-membership checks, and PGID resource management. Visible suspicious logic: `lan966x_mdb_restore_entries` keeps a `cpu_copy` variable outside the loop and never resets it per entry, and `lan966x_mdb_l2_add` masks `mdb_entry->ports` with `BIT(CPU_PORT)` under a comment that suggests the opposite operation.

## `sources/bpf-next/drivers/net/ethernet/microchip/lan966x/lan966x_mirror.c`
- Purpose and symbols: ingress/egress mirroring offload. It validates the monitor port, enforces a single active monitor destination, programs mirror masks/registers, and reports mirror stats by diffing port stats into `flow_stats`.
- Integration, risks, study notes: plugs into tc matchall/flower action handling via `lan966x_port_tc` bookkeeping. The design only supports one monitor port for the device at a time; that global restriction is the main behavioral constraint.

## `sources/bpf-next/drivers/net/ethernet/microchip/lan966x/lan966x_mqprio.c`
- Purpose and symbols: minimal mqprio offload glue; only accepts `NUM_PRIO_QUEUES` traffic classes and maps each class to one queue via `netdev_set_num_tc`/`netdev_set_tc_queue`.
- Integration, risks, study notes: intentionally simple and acts mostly as netdev queue metadata setup for higher-level schedulers like ETS/TAPRIO/CBS. Anything other than 8 classes is rejected outright.

## `sources/bpf-next/drivers/net/ethernet/microchip/lan966x/lan966x_phylink.c`
- Purpose and symbols: phylink MAC/PCS callbacks. It selects the per-port PCS, prepares SerDes mode, applies link-up/down changes into `lan966x_port_config_*`, exposes PCS state/config, and leaves `.mac_config` effectively empty.
- Integration, risks, study notes: this file is the bridge between generic phylink and the switch’s port-config logic. The empty `mac_config` means most substantive programming happens elsewhere; follow `lan966x_port_pcs_set`, `lan966x_port_status_get`, and `lan966x_port_config_up/down` next.

## `sources/bpf-next/drivers/net/ethernet/microchip/lan966x/lan966x_police.c`
- Purpose and symbols: ingress policer offload for a single per-port policer slot, converting byte/s and burst settings into ANA policer register units and exposing add/delete/stats helpers keyed by `police_id`.
- Integration, risks, study notes: tied to tc flower/matchall action parsing and per-port `lan966x_port_tc` bookkeeping. Limits are explicit: ingress only, no pps/peakrate/avrate/overhead, no shared-ingress-block support, and only one policer per port.
