## `sources/bpf-next/drivers/net/ethernet/ti/am65-cpsw-nuss.c`
- Purpose: main TI K3 AM65 CPSW NUSS Ethernet driver. It owns probe/remove, runtime PM, netdev lifecycle, DMA channel/descriptor setup, RX/TX fast paths, XDP, phylink MAC callbacks, VLAN/ALE programming, devlink switch-mode control, notifier registration, and suspend/resume.
- Important symbols/config:
  `struct am65_cpsw_common` is the hub object; `am65_cpsw_nuss_probe()` wires SoC data, I/O regions, ALE, CPTS, ports, DMA channels, netdevs, and notifiers. `am65_cpsw_nuss_common_open()/common_stop()` program global CPSW state. RX/TX queue creation is split into `am65_cpsw_create_rxqs()/txqs()` and lower-level DMA helpers.
  XDP entry points are `am65_cpsw_run_xdp()`, `am65_cpsw_xdp_tx_frame()`, `am65_cpsw_ndo_bpf()`, `am65_cpsw_ndo_xdp_xmit()`.
  Timestamping is controlled by `am65_cpsw_nuss_hwtstamp_set/get()` and integrated with CPTS through `am65_cpts_*`.
- Dependencies/integration:
  Strong coupling to TI UDMA/CPPI5 (`k3_udma_glue_*`, `k3_cppi_desc_pool_*`), ALE (`cpsw_ale_*`), MAC sliver (`cpsw_sl_*`), phylink, page_pool/XDP APIs, devlink, switchdev, and the QoS/CPTS submodules in sibling files.
  Device-tree parsing (`ethernet-ports`, `mdio`, `cpts`, PHYs, MAC addresses, optional serdes PHY) drives hardware topology.
- Risks:
  RX/TX teardown and cleanup paths are complex and highly stateful; errors around descriptor ownership, DMA unmap symmetry, or `usage_count`/PM balancing would be subtle.
  The driver mixes EMAC and switch modes, bridge offload, DSA compatibility tweaks, XDP, timestamping, and suspend/resume; mode transitions are a likely regression surface.
  Queue-stopping logic depends on descriptor availability thresholds and memory barriers.
- Study notes:
  Read this as layers: probe/init, port/netdev open/stop, DMA queue management, RX/TX datapath, phylink callbacks, then switch/devlink plumbing.
  Track `port_id` carefully: host port is `0`, external ports are indexed from `1`, while `common->ports[]` is zero-based via `am65_common_get_port(common, id)`.

## `sources/bpf-next/drivers/net/ethernet/ti/am65-cpsw-nuss.h`
- Purpose: shared driver interface and state layout for the NUSS core, QoS, switchdev, and CPTS helpers.
- Important symbols/config:
  `struct am65_cpsw_common` aggregates global device state: mapped registers, ALE, ports, DMA channels, PM/runtime state, switch mode, bridge members, devlink, notifiers, and suspend context.
  `struct am65_cpsw_port` holds per-port netdev/phylink/QoS/XDP/timestamp state. `struct am65_cpsw_tx_chn` and `struct am65_cpsw_rx_flow` define DMA/NAPI channel state.
  Quirk bits are `AM65_CPSW_QUIRK_I2027_NO_TX_CSUM` and `AM64_CPSW_QUIRK_DMA_RX_TDOWN_IRQ`.
- Dependencies/integration:
  Includes netdev, phylink, devlink, XDP, ringacc, and `am65-cpsw-qos.h`; it is the central contract across this driver subset.
- Risks:
  Many helper macros encode indexing assumptions (`HOST_PORT_NUM`, `am65_common_get_port(common, id)` subtracts 1). Misuse would cause off-by-one bugs.
  Feature fields such as `is_emac_mode`, `br_members`, `tx_ch_rate_msk`, and suspend context are shared across subsystems, so concurrent or partial updates can have cross-module effects.
- Study notes:
  Use this file first to understand ownership and lifetime of `common`, `port`, RX flows, TX channels, and per-netdev private data before reading the C files.

## `sources/bpf-next/drivers/net/ethernet/ti/am65-cpsw-qos.c`
- Purpose: QoS submodule implementing mqprio shaping, TAPRIO/EST scheduling, IET/MAC Merge handling, TX host-port rate limiting, and flower policer offload via ALE multicast/broadcast rate limits.
- Important symbols/config:
  `am65_cpsw_setup_mqprio()` maps Linux TCs/queues into CPSW priorities and optionally programs CIR/EIR shapers.
  `am65_cpsw_taprio_replace()` builds EST admin schedules, writes fetch RAM commands, coordinates CPTS ESTF timers, and manages admin/oper buffer flipping.
  IET support centers on `am65_cpsw_iet_commit_preemptible_tcs()`, verify-time programming, and common/global enable.
  `am65_cpsw_qos_ndo_tx_p0_set_maxrate()` rate-limits host port TX channels sequentially high-to-low.
- Dependencies/integration:
  Called from NUSS netdev ops (`ndo_setup_tc`, `ndo_set_tx_maxrate`) and phylink link-up/down callbacks.
  Depends on CPTS for EST timing (`am65_cpts_estf_enable/disable`, `am65_cpts_ns_gettime`) and ALE for policers.
- Risks:
  Hardware constraints are strict: sequential hi->lo shaping masks, no support for arbitrary TAPRIO command types, no cycle extension, and timer reprogramming restrictions.
  EST state spans software admin/oper pointers and hardware double buffers; state drift is possible if transition tracking is wrong.
  IET behavior is link-mode dependent and partly polled because hardware lacks a completion IRQ.
- Study notes:
  Separate concerns mentally: mqprio/shaper, IET, EST/TAPRIO, flower policers, and host-port maxrate. The EST/CPTS interaction is the most timing-sensitive part.

## `sources/bpf-next/drivers/net/ethernet/ti/am65-cpsw-qos.h`
- Purpose: QoS register definitions, per-port QoS state structs, and optional API surface for the QoS submodule.
- Important symbols/config:
  `struct am65_cpsw_qos` stores EST admin/oper schedules, link state, mqprio config, IET config, and ALE rate-limit cookies.
  Macros define register offsets and bitfields for IET, EST, fetch RAM, FIFO status, and shapers.
  The header provides `#if IS_ENABLED(CONFIG_TI_AM65_CPSW_QOS)` stubs so core code can compile without QoS support.
- Dependencies/integration:
  Included by `am65-cpsw-nuss.h`; functions here are invoked by NUSS datapath and phylink paths.
- Risks:
  The header contains duplicated register/bitfield macro blocks; values appear consistent in the visible text, but duplication raises maintenance risk and makes auditing harder.
  ABI-wise, the exported function set is configuration-dependent, so callers rely on stub semantics when QoS is off.
- Study notes:
  Treat this as the hardware contract for the QoS module. The EST/IET register bit definitions here explain the magic values written in `am65-cpsw-qos.c`.

## `sources/bpf-next/drivers/net/ethernet/ti/am65-cpsw-switchdev.c`
- Purpose: switchdev bridge/switch offload layer for CPSW switch mode. It handles STP state, bridge flags, VLAN/MDB programming, and FDB add/delete propagation into ALE.
- Important symbols/config:
  `am65_cpsw_port_attr_set()` handles switchdev attributes such as STP state and bridge flood flags.
  `am65_cpsw_port_obj_add()/obj_del()` map VLAN and MDB objects to ALE operations.
  FDB events are deferred through `struct am65_cpsw_switchdev_event_work` and `system_long_wq`, with actual ALE updates in `am65_cpsw_switchdev_event_work()`.
- Dependencies/integration:
  Depends on `am65_cpsw_port_dev_check()` from NUSS to limit offload to switch-mode ports.
  Uses `cpsw_ale_*` heavily; notifiers are registered/unregistered by the core driver.
- Risks:
  FDB add/delete is asynchronous and copies MAC addresses into separately allocated memory; leaks or lifetime mistakes would show up here.
  VLAN/PVID logic treats CPU port and external ports differently; bridge master versus port device handling is easy to get wrong.
- Study notes:
  Focus on how Linux bridge/switchdev objects are translated into ALE state. The split between blocking notifiers and deferred work explains why some operations happen under RTNL later.

## `sources/bpf-next/drivers/net/ethernet/ti/am65-cpsw-switchdev.h`
- Purpose: tiny feature gate for switchdev integration and `offload_fwd_mark` handling.
- Important symbols/config:
  When `CONFIG_TI_K3_AM65_CPSW_SWITCHDEV` is enabled, `am65_cpsw_nuss_set_offload_fwd_mark()` sets `skb->offload_fwd_mark`, and notifier registration functions are declared. Otherwise, inline stubs return `-EOPNOTSUPP` or no-op.
- Dependencies/integration:
  Used by the NUSS RX path to mark bridged-offload packets and by probe/remove paths for switchdev notifier management.
- Risks:
  Behavior changes materially with config; the core driver must tolerate both stub and real implementations.
- Study notes:
  This header is mostly compile-time plumbing, but `offload_fwd_mark` matters for avoiding software bridge re-forwarding of already offloaded traffic.

## `sources/bpf-next/drivers/net/ethernet/ti/am65-cpts.c`
- Purpose: CPTS/PTP hardware clock driver for AM65/K3. It provides PHC operations, RX/TX packet timestamp matching, external timestamp capture, periodic outputs, PPS, ESTF timers for TAPRIO, and suspend/resume state save/restore.
- Important symbols/config:
  `struct am65_cpts` holds register base, ptp_clock state, event pools/lists, TX skb queue, PPS/GenF/EstF state, and suspend context.
  `am65_cpts_create()/release()` allocate and initialize the PHC. `am65_cpts_interrupt()` drains the event FIFO.
  Packet timestamp paths are `am65_cpts_prep_tx_timestamp()`, `am65_cpts_tx_timestamp()`, `am65_cpts_rx_timestamp()`, with matching performed by event-list scans keyed by message type/sequence/port.
  `am65_cpts_estf_enable()/disable()` expose the EST timer interface used by QoS TAPRIO.
- Dependencies/integration:
  Integrates with kernel PTP framework, CPTS IRQs, clock framework, and network stack SKB timestamp APIs. Consumed directly by NUSS and QoS code.
- Risks:
  Event matching is time-based and pool-limited (`AM65_CPTS_MAX_EVENTS`); under load, pool exhaustion or delayed matching can drop timestamps.
  Several operations rely on tight register write ordering under locks (`adjfine`, time reads, FIFO handling); races would be subtle.
  Suspend/resume restores both clock state and generator state, which is correctness-critical for PTP/EST continuity.
- Study notes:
  Understand three separate planes: PHC timekeeping, packet timestamp event matching, and generator/timer outputs. The TX path is deferred: xmit prepares metadata, completion queues skb, PTP worker matches it later.

## `sources/bpf-next/drivers/net/ethernet/ti/am65-cpts.h`
- Purpose: public interface for the CPTS module, including ESTF timer control and RX/TX timestamp hooks.
- Important symbols/config:
  Declares `struct am65_cpts_estf_cfg` and the exported APIs `am65_cpts_create/release`, timestamp helpers, PHC index getter, nanosecond time getter, ESTF enable/disable, and suspend/resume.
  Provides stubbed inline fallbacks when `CONFIG_TI_K3_AM65_CPTS` is disabled.
- Dependencies/integration:
  Used by NUSS and QoS; the compile-time stubs let those modules build even without CPTS support.
- Risks:
  As with switchdev/QoS headers, semantics change with config: callers must treat no-op stubs as feature absence rather than success of real hardware work.
  The disabled-config `am65_cpts_ns_gettime()` returns `0`, which could be dangerous if higher layers forget to gate feature use.
- Study notes:
  This header cleanly shows which CPTS services the rest of the driver expects: PHC registration is hidden, while packet timestamp and EST timer hooks are explicit.

## `sources/bpf-next/drivers/net/ethernet/ti/cpsw-common.c`
- Purpose: small shared helper for extracting TI Ethernet MAC addresses from SoC control-module/syscon registers across several older TI platforms.
- Important symbols/config:
  `ti_cm_get_macid()` dispatches by machine/device compatibility to SoC-specific register layouts implemented in `davinci_emac_3517_get_macid()` and `cpsw_am33xx_cm_get_macid()`.
  Uses syscon phandles and register offsets such as `0x630`, `0x110`, `0x30`, `0x514`.
- Dependencies/integration:
  Depends on DT compatibility strings and syscon/regmap. Exported as `EXPORT_SYMBOL_GPL` for reuse by other TI Ethernet drivers.
- Risks:
  Entirely DT/compatibility driven; wrong machine match or syscon layout means silent wrong MAC retrieval.
  If the syscon phandle is missing, some paths intentionally return `0`, so callers must still validate the resulting address.
- Study notes:
  This file is a pure utility and not directly tied to AM65 NUSS logic in the visible subset.

## `sources/bpf-next/drivers/net/ethernet/ti/cpsw-phy-sel.c`
- Purpose: helper platform driver that programs TI CPSW GMII/RMII/RGMII mode-selection registers based on PHY interface mode.
- Important symbols/config:
  `cpsw_gmii_sel_am3352()` and `cpsw_gmii_sel_dra7xx()` encode SoC-specific register layouts and mode bits.
  `cpsw_phy_sel()` is the exported entry point; it locates the companion `cpsw-phy-sel` platform device via phandle/child node and invokes the SoC-specific callback.
  Probe maps the `gmii-sel` register and reads `rmii-clock-ext`.
- Dependencies/integration:
  Depends on a separate DT-described helper device and uses `bus_find_device()` against `platform_bus_type`.
  Exported for use by CPSW drivers that need to switch PHY interface wiring at runtime/probe time.
- Risks:
  The exported helper reuses the `dev` variable for both caller and found device; error reporting after a failed `bus_find_device()` uses that same variable, which is slightly awkward to reason about.
  Unsupported PHY modes default to MII with warnings; that is permissive but could mask DT mistakes.
- Study notes:
  This is platform glue, not datapath code. The key thing to retain is that TI CPSW sometimes needs an auxiliary driver to program PHY-mode muxing outside the main MAC driver.
