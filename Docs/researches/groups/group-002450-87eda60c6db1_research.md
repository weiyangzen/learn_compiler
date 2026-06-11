## `sources/bpf-next/drivers/net/ethernet/freescale/dpaa2/dpaa2-eth.c`
- Purpose: main DPAA2 Ethernet netdev driver. It owns probe/remove, DPNI/DPIO/DPCON/DPBP binding, NAPI polling, Rx/Tx data paths, XDP/AF_XDP, timestamping, flow queue setup, pause/taildrop, IRQ and link-state handling.
- Important symbols: `struct dpaa2_eth_priv` is the driver hub; `dpaa2_eth_rx`, `dpaa2_eth_tx`, `dpaa2_eth_tx_conf`, `dpaa2_eth_poll` are the core runtime paths; `dpaa2_eth_setup_dpni/dpio/default_dpbp/bind_dpni` build hardware state; `dpaa2_eth_set_dist_key`, `dpaa2_eth_set_hash`, `dpaa2_eth_set_default_cls` program distribution/classification; `dpaa2_eth_hwtstamp_*` and `dpaa2_eth_enable_tx_tstamp` implement PTP/one-step behavior.
- Dependencies/configuration: heavy use of MC firmware APIs (`dpni_*`, `dpbp_*`, `dpcon_*`), QBMan/DPIO helpers (`dpaa2_io_*`), Linux netdev/NAPI/XDP/AF_XDP/phylink/devlink APIs, and PTP via exported global `dpaa2_ptp`. Version gates are pervasive (`dpaa2_eth_cmp_dpni_ver`) for enqueue mode, pause, hash/classifier APIs, and direct one-step register programming.
- Integration role: this file ties the DPAA2 hardware objects to Linux networking semantics. Headers define layout/constants, `dpaa2-ethtool.c` exposes control/statistics, `dpaa2-mac.c` provides PHY/phylink/MAC coupling, `dpaa2-ptp.c` provides the shared clock object, and devlink/debugfs helpers are called but not defined here.
- Risks: many ownership transitions across DMA map/unmap, page freeing, S/G recycling, and XDP redirect fallback paths; partial enqueue handling in `__dpaa2_eth_tx` looks sensitive because multi-FD GSO enqueue accounting/error cleanup is subtle; one-step timestamping serializes via `onestep_tstamp_lock` and workqueue, so missed unlocks would stall traffic; channel/FQ affinity and probe error unwinds are long and easy to regress.
- Study notes: trace the lifecycle in order `probe -> setup_* -> register_netdev`, then runtime `IRQ/CDAN -> NAPI poll -> consume_frames -> rx/tx_conf`; for transmit, compare `build_single_fd`, `build_sg_fd`, `build_gso_fd`; for receive, compare single-buffer, S/G, copybreak, and XDP paths; note that `priv->enqueue` is selected dynamically between QDID and FQID-based modes.

## `sources/bpf-next/drivers/net/ethernet/freescale/dpaa2/dpaa2-eth.h`
- Purpose: shared driver ABI/header for DPAA2 Ethernet. It defines buffer sizes/layout, queue/channel/private structures, feature/version checks, SW annotation format, classification key helpers, and exported cross-file entry points.
- Important symbols/configuration: `struct dpaa2_eth_priv`, `dpaa2_eth_channel`, `dpaa2_eth_fq`, `dpaa2_eth_bp`, and `dpaa2_eth_swa` are the core state objects; buffer/headroom constants (`DPAA2_ETH_RX_HWA_SIZE`, `DPAA2_ETH_TX_HWA_SIZE`, `DPAA2_ETH_SWA_SIZE`, alignment macros) describe hardware-visible memory layout; `dist_fields` IDs and helper macros define hash/flow-steering field space.
- Dependencies: imports Linux netdev/XDP/devlink/DCB types plus DPAA2 management/control headers (`dpni.h`, `dpni-cmd.h`, `dpaa2-fd.h`, `dpaa2-io.h`) and local MAC/trace/debug headers.
- Integration role: this header is the contract between the main datapath, ethtool support, MAC support, AF_XDP helpers, devlink code, and PTP-aware transmit logic. Inline helpers like `dpaa2_get_fas/ts/fapr/faead`, `dpaa2_eth_needed_headroom`, and version predicates keep layout and capability logic centralized.
- Risks: `struct dpaa2_eth_swa` must remain within `DPAA2_ETH_SWA_SIZE`; annotation offsets and alignment macros are hardware ABI, so changes are high-risk; several behaviors depend on DPNI option bits and firmware version macros, so using the wrong predicate would silently misconfigure features.
- Study notes: read this before the `.c` files. It explains why Rx/Tx buffer offsets, taildrop thresholds, queue counts, XDP constraints, and classification key sizing look the way they do.

## `sources/bpf-next/drivers/net/ethernet/freescale/dpaa2/dpaa2-ethtool.c`
- Purpose: ethtool control/statistics layer for the DPAA2 Ethernet netdev.
- Important symbols: `dpaa2_ethtool_stats` and `dpaa2_ethtool_extras` define exported counter order; `dpaa2_eth_get_ethtool_stats` aggregates MC stats, per-CPU driver stats, per-channel stats, instantaneous FQ/BP counts, and MAC stats; `dpaa2_eth_update_cls_rule` plus the `prep_*_rule` helpers implement ethtool RX flow classification programming.
- Dependencies/configuration: depends on `dpaa2-eth.h` helpers for class-key offsets/sizes and on MAC helpers for phylink-facing ethtool ops and MAC statistics. Classification programming uses `dpni_add_fs_entry/remove_fs_entry` and respects whether key masking is supported.
- Integration role: maps driver capabilities into user-visible knobs: pause params, hash fields, coalescing, timestamp info, copybreak tunable, channels, and RX classifier rules. It also exposes hardware/driver/queue/buffer stats in a combined ethtool view.
- Risks: the stats array ordering must stay synchronized with DPNI statistics page layout; non-masking FS mode only supports one effective key shape at a time, enforced via `priv->rx_cls_fields`; rule parsing only supports a limited subset of ethtool flow types and rejects unsupported masks/fields.
- Study notes: if researching user control surface, start here after the header. The `prep_*_rule` helpers show exactly which header fields the driver can offload and how they map into the DPAA2 classifier key.

## `sources/bpf-next/drivers/net/ethernet/freescale/dpaa2/dpaa2-mac.c`
- Purpose: reusable DPAA2 MAC/phylink support library used by both Ethernet and switch drivers. It manages DPMAC discovery, phylink/PCS/SerDes setup, link state programming, and MAC statistics retrieval.
- Important symbols: `dpaa2_mac_open/connect/start/stop/disconnect/close` define the MAC lifecycle; `dpaa2_mac_phylink_ops` bridges phylink callbacks into DPMAC link/protocol programming; `dpaa2_mac_setup_stats` and `dpaa2_mac_get_*stats` implement bundled/standard MAC counter access.
- Dependencies/configuration: depends on `dpmac_*` MC APIs, phylink, Lynx PCS, OF/ACPI firmware-node discovery, and optional SerDes PHY control. Feature bits are version-gated (`PROTOCOL_CHANGE`, `STATS_BUNDLE`, `STANDARD_STATS`) based on DPMAC API version.
- Integration role: hides MAC endpoint complexity from upper drivers. `dpaa2-eth.c` uses it for external PHY/backplane-managed links; switch ethtool code reuses the same stats helpers.
- Risks: firmware-node lookup and PCS/SerDes attachment are topology-sensitive and can defer probe; protocol change is only attempted when supported and when a SerDes PHY exists; stats DMA buffers are persistent shared resources, so allocation/cleanup mismatches would leak memory or break reads.
- Study notes: follow `open -> connect -> phylink_* -> start` for bring-up. The distinction between MAC-only links and PHY/backplane links explains why `dpaa2-eth.c` sometimes updates carrier directly and sometimes delegates to phylink.

## `sources/bpf-next/drivers/net/ethernet/freescale/dpaa2/dpaa2-mac.h`
- Purpose: public header for the DPMAC helper library.
- Important symbols: `struct dpaa2_mac` stores MC object state, phylink state, interface mode, PCS/SerDes handles, and preallocated stats DMA buffers; `dpaa2_mac_is_type_phy()` is the key predicate used by callers to decide whether phylink owns link management.
- Dependencies: pulls in OF/phylink headers plus DPMAC control headers.
- Integration role: defines the cross-file interface consumed by `dpaa2-eth.c` and `dpaa2-switch-ethtool.c` for MAC lifecycle and statistics.
- Risks: callers assume `dpaa2_mac_is_type_phy()` semantics for locking and carrier handling; the header exposes multiple stats buffer members, so implementation and callers must stay consistent on which feature gates populate them.
- Study notes: small but important. It is the cleanest summary of what the MAC library owns versus what the main Ethernet driver owns.

## `sources/bpf-next/drivers/net/ethernet/freescale/dpaa2/dpaa2-ptp.c`
- Purpose: DPAA2 PTP clock driver for the DPRTC management object. It creates the shared `ptp_qoriq` clock used by the Ethernet driver for timestamping.
- Important symbols: `dpaa2_ptp_caps` defines clock capabilities; `dpaa2_ptp_enable` toggles PPS/external timestamp interrupt mask bits; `dpaa2_ptp_probe/remove` allocate the MC portal, open DPRTC, map registers from the `fsl,dpaa2-ptp` DT node, register IRQs, initialize `ptp_qoriq`, and publish globals `dpaa2_ptp` and `dpaa2_phc_index`.
- Dependencies/configuration: depends on MC DPRTC APIs, device tree node `"fsl,dpaa2-ptp"`, `ptp_qoriq` support, and threaded IRQ handling. The Ethernet driver consumes the exported globals rather than directly binding this device.
- Integration role: provides the hardware clock and interrupt-driven PPS/EXTTS event delivery used by DPAA2 Ethernet timestamping paths.
- Risks: probe succeeds only if both the DPRTC object and the DT MMIO node are available; globals mean consumers depend on singleton-style initialization order; IRQ enable/mask/state handling errors would break PTP events even if the clock probes.
- Study notes: short file, but important for understanding why `dpaa2-eth.c` gates HW timestamping on `dpaa2_ptp` and why one-step code reads time through `dpaa2_ptp->caps.gettime64`.

## `sources/bpf-next/drivers/net/ethernet/freescale/dpaa2/dpaa2-ptp.h`
- Purpose: minimal shared header for the DPAA2 PTP driver.
- Important symbols: only exports `dpaa2_phc_index` and `dpaa2_ptp`, plus includes DPRTC command definitions and `ptp_qoriq` types.
- Dependencies: `linux/fsl/ptp_qoriq.h`, `dprtc.h`, `dprtc-cmd.h`.
- Integration role: lets the Ethernet datapath and ethtool timestamp-info path reference the global PTP clock object and PHC index without pulling in the PTP implementation file.
- Risks: singleton globals couple consumers to one active DPAA2 PTP instance and to probe/remove ordering.
- Study notes: mostly an integration header; the unusual include guard name `__RTC_H` is worth noting if searching for it elsewhere.

## `sources/bpf-next/drivers/net/ethernet/freescale/dpaa2/dpaa2-switch-ethtool.c`
- Purpose: ethtool support for DPAA2 Ethernet switch ports.
- Important symbols: `dpaa2_switch_port_ethtool_ops` exposes link settings, stats, and MAC stats; `dpaa2_switch_ethtool_counters` lists DPSW port counters; `dpaa2_switch_ethtool_get_stats` combines switch-port counters with DPMAC stats when a MAC exists.
- Dependencies/configuration: depends on switch core types from `dpaa2-switch.h`, DPSW MC APIs, phylink when the switch port is PHY-backed, and the shared `dpaa2_mac_*` helpers.
- Integration role: mirrors the standalone Ethernet driver’s ethtool surface but for switch ports, using DPSW link configuration for non-PHY ports and delegated phylink ops for PHY ports.
- Risks: link-setting changes temporarily disable the switch interface; MAC stats are conditional because a switch port may not have an associated DPMAC; firmware API version lookup failure downgrades only the displayed FW version.
- Study notes: compare with `dpaa2-ethtool.c` to see what functionality is shared at the MAC layer versus what is specific to DPNI versus DPSW objects.

## `sources/bpf-next/drivers/net/ethernet/freescale/dpaa2/dpaa2-switch-flower.c`
- Purpose: TC flower/matchall offload support for DPAA2 switch filter blocks, covering ACL-style actions and mirroring.
- Important symbols: `dpaa2_switch_flower_parse_key` converts flow dissector matches into `dpsw_acl_key`; `dpaa2_switch_acl_tbl_add_entry/remove_entry` maintain ordered ACL precedence in hardware and a linked list in software; `dpaa2_switch_cls_flower_replace/destroy` and `dpaa2_switch_cls_matchall_replace/destroy` are the main offload entry points.
- Dependencies/configuration: uses flow dissector / TC action APIs, DPSW ACL and reflection MC APIs, and switch-private list/block structures from `dpaa2-switch.h`. Mirroring is limited by a single switch-wide mirror port.
- Integration role: this is the switch’s policy offload layer, translating Linux TC rules into DPSW ACL entries or ingress reflection rules and keeping software ordering/cookie tracking coherent with hardware precedence.
- Risks: supported key/action space is intentionally narrow; precedence maintenance rewrites neighboring ACL entries when inserting/removing, so failures mid-update are delicate; mirroring validates VLAN membership per port and rejects multiple mirror destinations.
- Study notes: separate the two pipelines mentally: ACL entries program `dpsw_acl_*`, mirror entries program `dpsw_if_add/remove_reflection`. Cookie-indexed linked lists are the software source of truth for later destroy operations.
