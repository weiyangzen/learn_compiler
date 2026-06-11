## `sources/bpf-next/drivers/net/ethernet/ti/cpsw.c`
- Legacy CPSW netdev driver for TI switch IP, covering probe/remove, net_device ops, ALE/VLAN programming, PHY link management, CPDMA RX/TX, CPTS timestamping, XDP receive/transmit, and suspend/resume. It supports both shared-switch mode and `dual_emac` mode, with `usage_count` gating shared hardware lifetime.
- Key configuration and symbols: module params `debug_level`, `ale_ageout`, `rx_packet_max`, `descs_pool_size`; `for_each_slave`; `cpsw_ndo_open/stop/start_xmit`; `cpsw_rx_handler`; `cpsw_adjust_link`; `cpsw_probe_dt` parsing older DT properties (`slaves`, `active_slave`, `cpdma_channels`, `bd_ram_size`, `mac_control`, child `slave` nodes with `phy-handle`/`phy_id`/fixed-link). Main dependencies are `cpsw_ale`, `cpsw_priv`, `cpsw_sl`, `cpts`, and `davinci_cpdma`.
- Integration/risk notes: RX path reuses page-pool pages and can redirect via XDP before building SKBs; multicast/VLAN state is synchronized into ALE; dual-EMAC shares ALE/DMA/IRQs across netdevs, so open/stop/error handling is stateful and easy to regress. The file is a good reference for classic CPSW behavior before the switchdev split in `cpsw_new.c`.

## `sources/bpf-next/drivers/net/ethernet/ti/cpsw.h`
- Small shared header with MAC packing helpers and external hooks for PHY-mode selection and SoC MAC address retrieval.
- Important symbols: `mac_hi`, `mac_lo`, `cpsw_phy_sel()` with a `CONFIG_TI_CPSW_PHY_SEL` stub fallback, and `ti_cm_get_macid()`.
- Integration/risk notes: this header is intentionally thin; most behavior lives in `cpsw_priv*` and driver files. The `cpsw_phy_sel` stub means call sites must tolerate it being a no-op when the config is disabled.

## `sources/bpf-next/drivers/net/ethernet/ti/cpsw_ale.c`
- Implements the CPSW Address Lookup Engine backend: raw table field extraction/writes, unicast/multicast/VLAN entry management, flush/aging logic, register control APIs, rate limiting, and NetCP/K3 policer/classifier setup.
- Important symbols/configuration: `struct cpsw_ale_dev_id` variant table, `vlan_entry_*` field layouts, `cpsw_ale_add_ucast/mcast/vlan`, `cpsw_ale_del_*`, `cpsw_ale_control_{get,set}`, `cpsw_ale_start/stop/create`, and `cpsw_ale_classifier_setup_default`. Dependencies are MMIO, `regmap_field`, timers, and `cpsw_ale.h`.
- Integration/risk notes: almost all lookups are linear scans over ALE entries, so correctness matters more than algorithmic elegance. One subtle risk is that `ale_controls[]` is static global state and is mutated in `cpsw_ale_create()` for NU-switch variants; multiple heterogeneous ALE instances in one kernel would share those modified descriptors.

## `sources/bpf-next/drivers/net/ethernet/ti/cpsw_ale.h`
- Public interface for the ALE subsystem, exposing configuration parameters, control enums, entry flags, runtime state, and exported ALE operations.
- Important symbols: `struct cpsw_ale_params`, `struct cpsw_ale`, `enum cpsw_ale_control`, `ALE_*` flags (`ALE_VLAN`, `ALE_SECURE`, `ALE_PORT_HOST`, multicast states), and API entry points like `cpsw_ale_add_vlan`, `cpsw_ale_set_allmulti`, `cpsw_ale_rx_ratelimit_*`, `cpsw_ale_classifier_setup_default`.
- Integration/risk notes: this header codifies hardware assumptions such as `ALE_ENTRY_BITS == 68` and host/slave port bit meanings. `cpsw_ale_get_vlan_p0_untag()` exposes host-port untag state that is later consumed by RX VLAN decapsulation in shared code.

## `sources/bpf-next/drivers/net/ethernet/ti/cpsw_ethtool.c`
- Shared ethtool implementation for both legacy and switchdev drivers, handling stats exposure, interrupt coalescing, pause/WOL/link settings, register dump, queue/channel reconfiguration, ring sizing, and timestamp capability reporting.
- Important symbols: stats descriptor tables `cpsw_gstrings_stats` and `cpsw_gstrings_ch_stats`; `cpsw_set_coalesce`; `cpsw_get_ethtool_stats`; `cpsw_set_channels_common`; `cpsw_set_ringparam`; `cpsw_get_ts_info`. Dependencies are `cpsw_priv`, CPDMA stats APIs, CPTS, PHY helpers, and runtime PM.
- Integration/risk notes: channel/ring reconfiguration temporarily suspends datapath and can close devices on failure via `cpsw_fail()`, so it is operationally invasive. Coalescing math clamps user input to hardware pacing limits and programs both RX and TX pacing together.

## `sources/bpf-next/drivers/net/ethernet/ti/cpsw_new.c`
- Newer CPSW front-end driver focused on switchdev-style operation: it creates one netdev per slave port, supports runtime switch-mode vs dual-MAC toggling via devlink, manages bridge offload state, and reuses common CPDMA/ALE/XDP/CPTS code from `cpsw_priv.c`.
- Important symbols/configuration: `cpsw_is_switch_en`, devlink params `switch_mode` and `ale_bypass`, `cpsw_probe_dt()` parsing `ethernet-ports` children and `ti,dual-emac-pvid`, `cpsw_create_ports`, `cpsw_ndo_open/stop`, `cpsw_netdevice_event`, and runtime mode transitions in `cpsw_dl_switch_mode_set`.
- Integration/risk notes: this file shifts semantics from “one switch netdev plus optional second EMAC” to “port netdevs backed by shared host DMA,” which is why `emac_port` numbering and ALE programming differ from `cpsw.c`. Runtime mode switching rewrites ALE/PVID/TX minimum packet assumptions in-place; it is RTNL-serialized, but still a high-regression area because bridge membership, VLAN state, and per-port QoS must remain coherent.

## `sources/bpf-next/drivers/net/ethernet/ti/cpsw_priv.c`
- Shared implementation core for both drivers: interrupt control, NAPI pollers, RX VLAN decapsulation, common probe-time hardware init, XDP/page-pool plumbing, TX timeout recovery, channel budget splitting, traffic shaping, MQPRIO/CBS, clsflower policer offload, and CPTS hardware timestamp programming.
- Important symbols: global function pointer `cpsw_slave_index`, `cpsw_init_common`, `cpsw_split_res`, `cpsw_fill_rx_channels`, `cpsw_create_xdp_rxqs`, `cpsw_run_xdp`, `cpsw_ndo_set_tx_maxrate`, `cpsw_ndo_setup_tc`, and `cpsw_hwtstamp_{get,set}`. Dependencies span ALE, sliver MAC wrapper, CPDMA, CPTS, page_pool, XDP, flow offload, and runtime PM.
- Integration/risk notes: `cpsw_slave_index` is process-global state set by each driver probe, so concurrent use of both front-end drivers would rely on them agreeing on semantics. `cpsw_init_common()` hardcodes classic ALE device ID `"cpsw"` and version-specific register layouts, while the QoS code tightly couples CPDMA rate limiting, FIFO shaping, and link-speed-derived budget splitting.

## `sources/bpf-next/drivers/net/ethernet/ti/cpsw_priv.h`
- Internal shared header defining register layouts, hardware constants, common/slave/private structs, debug macros, XDP metadata layout, and the exported helper surface used across the CPSW implementation files.
- Important symbols/configuration: version IDs `CPSW_VERSION_{1..4}`, offsets for v1/v2 blocks, queue/packet constants, `struct cpsw_common`, `struct cpsw_priv`, `struct cpsw_slave`, `CPSW_XMETA_OFFSET`, XDP handle tagging helpers, and all shared function prototypes.
- Integration/risk notes: the header bakes in classic CPSW assumptions such as `CPSW_SLAVE_PORTS_NUM == 2`, `CPSW_ALE_PORTS_NUM == 3`, and `CPSW_MAX_QUEUES == 8`. Many files depend on these constants matching hardware reality, so this header is the best place to study model assumptions before touching behavior.

## `sources/bpf-next/drivers/net/ethernet/ti/cpsw_sl.c`
- Hardware abstraction for the CPSW “sliver” MAC submodule, normalizing per-SoC register maps and supported MACCONTROL feature bits, and providing reset/idleness helpers plus register read/write wrappers.
- Important symbols: register maps `cpsw_sl_reg_map_*`, device match table `cpsw_sl_id_match`, `cpsw_sl_get`, `cpsw_sl_reset`, `cpsw_sl_ctl_set/clr/reset`, and `cpsw_sl_wait_for_idle`.
- Integration/risk notes: unsupported registers are handled as logged no-ops via `CPSW_SL_REG_NOTUSED`, which keeps callers simple but can hide missing-feature assumptions unless logs are watched. `idle_mask` differs by hardware generation, so link-stop/reset paths depend on correct device-ID selection.

## `sources/bpf-next/drivers/net/ethernet/ti/cpsw_sl.h`
- Public interface for sliver accessors and MACCONTROL feature bits.
- Important symbols: `enum cpsw_sl_regs`, the `CPSW_SL_CTL_*` bit definitions, and the basic sliver API (`cpsw_sl_get`, reset, ctl set/clear, idle wait, raw reg read/write).
- Integration/risk notes: feature bits are the contract used by link-adjust and timestamp setup code in the higher layers. If a bit is not in a matched device’s `control_features`, `cpsw_sl_ctl_set/clr` will reject it.

## `sources/bpf-next/drivers/net/ethernet/ti/cpsw_switchdev.c`
- Switchdev bridge/VLAN/MDB/FDB offload layer for the new driver, translating bridge notifier events into ALE state changes and managing async FDB programming.
- Important symbols: `cpsw_port_attr_set`, `cpsw_port_vlan_add/del`, `cpsw_port_mdb_add/del`, `cpsw_switchdev_event_work`, and notifier registration helpers. It depends on `switchdev`, bridge flags/STP state enums, ALE operations, and `cpsw_port_dev_check()` from `cpsw_new.c`.
- Integration/risk notes: VLAN membership and PVID updates are programmed directly into ALE plus per-port VLAN registers; CPU-port vs front-panel behavior is inferred from `orig_dev`. FDB add/del is deferred to `system_long_wq`, with copied MAC data and `dev_hold()` to keep the netdev alive, so ordering and teardown interactions are important to audit.

## `sources/bpf-next/drivers/net/ethernet/ti/cpsw_switchdev.h`
- Tiny header exposing switchdev integration entry points for the new driver.
- Important symbols: `cpsw_port_dev_check`, `cpsw_switchdev_register_notifiers`, and `cpsw_switchdev_unregister_notifiers`.
- Integration/risk notes: the small API surface is intentional; most switchdev logic stays in the `.c` file. `cpsw_port_dev_check()` is the key gate that prevents switchdev callbacks from running on non-switch-mode or legacy-driver netdevs.
