## `sources/bpf-next/net/ethtool/ioctl.c`
- Purpose: legacy `SIOCETHTOOL` ioctl dispatcher and compatibility layer. It translates userspace `ETHTOOL_*` commands into `net_device->ethtool_ops` calls, enforces capability checks, handles user-copy marshalling, and emits modern netlink notifications after successful mutations.
- Important symbols: `__dev_ethtool()` is the main command switch under `rtnl_lock()` and `netdev_lock_ops()`. `dev_ethtool()` wraps it with command prefetch and devlink compatibility state. Helper families cover feature flags (`ethtool_get/set_features()`, `__ethtool_get/set_flags()`), link settings (`__ethtool_get_link_ksettings()`, `ethtool_get/set_link_ksettings()`, legacy conversion helpers), RSS/RXNFC (`ethtool_get/set_rxfh*()`, `ethtool_get/set_rxnfc()`), EEPROM/module access, coalesce/rings/channels/pause/WoL/EEE/FEC/tunables, and notification helpers like `ethtool_notify()`.
- Dependencies: heavy use of `ethtool_ops`, optional `ethtool_phy_ops`, PHY/SFP helpers, devlink fallback (`netdev_to_devlink_get()`), queue-busy checks, PM runtime, RTNL/netdev ops locking, and kernel usercopy APIs. Exports utility symbols used elsewhere: `ethtool_op_get_link`, `ethtool_op_get_ts_info`, link-mode conversion helpers, RSS key fill, RX flow rule creation/destruction.
- Integration role: this is the backward-compatible control plane for drivers still serving ioctl callers. It also bridges old operations into newer subsystems via `ethtool_notify()` and devlink compatibility for firmware flash / running version reporting.
- Risks: very large switch surface and many user-controlled variable-length copies; correctness depends on strict size handshakes (`link_mode_masks_nwords`, RSS sizes, RXNFC compat layout). Locking is subtle around RSS context xarrays, PM runtime, `begin/complete`, and `ethtool_phys_id()` temporarily dropping RTNL. The file also mixes old and new APIs, so behavior drift between ioctl and netlink paths is a maintenance hazard.
- Study notes: trace one end-to-end path such as `ETHTOOL_GLINKSETTINGS`, `ETHTOOL_SRSSH`, or `ETHTOOL_GMODULEEEPROM` to learn common patterns: validate ops, copy struct header, allocate buffers, call driver, copy back, notify on success. The RX flow rule builder at the end is a separate reusable translation from legacy flow specs to flow dissector/action objects.

## `sources/bpf-next/net/ethtool/linkinfo.c`
- Purpose: generic-netlink GET/SET handler for link identity fields from `ethtool_link_settings`: port type, PHY address, MDIX, and transceiver.
- Important symbols: `linkinfo_prepare_data()` retrieves `ethtool_link_ksettings`; `linkinfo_fill_reply()` serializes selected `base` fields; `ethnl_set_linkinfo()` updates mutable fields via `ethnl_update_u8()` and calls `set_link_ksettings()`.
- Dependencies: `common.h`, `netlink.h`, unified `ethnl_request_ops`, and the core helper `__ethtool_get_link_ksettings()` from `ioctl.c`.
- Integration role: netlink analogue of a small subset of legacy link setting operations, registered via `ethnl_linkinfo_request_ops` and producing `ETHTOOL_MSG_LINKINFO_NTF` notifications on change.
- Risks: only exposes a subset of `ethtool_link_settings`; unsupported drivers fail early if either get/set op is missing. Error reporting relies on extack strings, so callers get better diagnostics than ioctl.
- Study notes: useful minimal example of the ethnl request pattern: define policy, prepare reply data, compute size, fill skb, then optional set validation and mutation.

## `sources/bpf-next/net/ethtool/linkmodes.c`
- Purpose: generic-netlink GET/SET path for advertised/peer link modes and related negotiated parameters such as autoneg, speed, lanes, duplex, master/slave config, and rate matching.
- Important symbols: `linkmodes_prepare_data()` populates `ethtool_link_ksettings` and suppresses `lanes` if driver lacks `cap_link_lanes_supported`. `ethnl_auto_linkmodes()` recomputes advertised modes from requested speed/lanes/duplex when autoneg is on and no explicit bitset was supplied. `ethnl_update_linkmodes()` is the main mutation helper. `ethnl_check_linkmodes()` validates master/slave and lane values.
- Dependencies: `bitset.h` for named bitset encoding, `link_mode_names` / `link_mode_params`, and `set_link_ksettings`/`get_link_ksettings` ethtool ops.
- Integration role: richer netlink replacement for legacy link mode ioctls, including compact/non-compact bitset encoding and explicit notification command `ETHTOOL_MSG_LINKMODES_NTF`.
- Risks: correctness depends on alignment between `link_mode_names`, `link_mode_params`, and kernel bit positions. The auto-advertising rewrite can surprise callers if they change speed/duplex under autoneg without supplying explicit `OURS` bitset. Lanes handling has driver-capability-dependent semantics.
- Study notes: compare this file with `linkinfo.c`; both mutate `ethtool_link_ksettings`, but `linkmodes.c` owns the bitset-heavy part and extra policy validation.

## `sources/bpf-next/net/ethtool/linkstate.c`
- Purpose: generic-netlink GET handler for dynamic link state, including carrier, SQI/SQI max, optional extended link state/substate, and optional link statistics.
- Important symbols: `linkstate_get_sqi()` / `_max()` query PHY driver callbacks under `phydev->lock`; `linkstate_prepare_data()` gathers link state, optional ext-state, and optional stats; `linkstate_sqi_valid()` decides whether SQI attributes are emitted.
- Dependencies: PHY core (`phy_device`, `phy_ethtool_get_link_ext_stats()`), `__ethtool_get_link()`, and driver callbacks `get_link_ext_state` / `get_link_ext_stats`.
- Integration role: read-only netlink endpoint for operational status reporting. It supports optional PHY selection via the PHY-aware request header policy.
- Risks: SQI errors are filtered so only “critical” negatives abort; `-EOPNOTSUPP` and `-ENETDOWN` are silently treated as absent data. Consumers must not assume all attributes are present even when linkstate reply succeeds.
- Study notes: this file shows how ethnl combines device-level and PHY-level data in one reply and conditionally includes stats only when `ETHTOOL_FLAG_STATS` is requested.

## `sources/bpf-next/net/ethtool/mm.c`
- Purpose: generic-netlink support and core helper logic for MAC Merge / Frame Preemption state (`ETHTOOL_MSG_MM_*`), including software verification state machine helpers for drivers lacking hardware verification.
- Important symbols: request path uses `mm_prepare_data()`, `mm_fill_reply()`, `ethnl_set_mm()`, and `ethnl_mm_request_ops`. The reusable software-verification API is the second half: `ethtool_mmsv_init()`, `ethtool_mmsv_set_mm()`, `ethtool_mmsv_get_mm()`, `ethtool_mmsv_link_state_handle()`, `ethtool_mmsv_event_handle()`, `ethtool_mmsv_verify_timer()`, and `ethtool_dev_mm_supported()`.
- Dependencies: `ethtool_ops->{get_mm,set_mm,get_mm_stats}`, netlink helpers, timers, spinlocks, and driver-supplied `ethtool_mmsv_ops` callbacks (`configure_tx`, `configure_pmac`, `send_mpacket`).
- Integration role: both control plane and reusable implementation. The request side exposes MM state/config to userspace; the exported `mmsv_*` helpers let drivers reuse a core verification FSM rather than implement clause-99 style retries and event handling themselves.
- Risks: timer/event concurrency is central; state changes happen under `mmsv->lock`, with `timer_shutdown_sync()` used before reconfiguration. Validation in `ethnl_set_mm()` enforces key invariants (`verify_enabled` requires TX enabled; TX enabled requires pMAC enabled), but driver misuse of the helper callbacks could still desynchronize software and hardware state.
- Study notes: split study into two layers. First, the ethnl request ops are straightforward. Second, the `mmsv` state machine is the interesting reusable subsystem and worth tracing separately.

## `sources/bpf-next/net/ethtool/module.c`
- Purpose: generic-netlink support for transceiver module state, mainly module power mode GET/SET and asynchronous module firmware flashing actions plus progress/error notifications.
- Important symbols: `module_prepare_data()` and `ethnl_set_module()` handle power mode policy. Firmware flashing is driven by `ethnl_act_module_fw_flash()`, `ethnl_module_fw_flash_validate()`, `module_flash_fw_schedule()`, `module_flash_fw_work_init()`, background `module_flash_fw_work()`, and notification helpers `ethnl_module_fw_flash_ntf_*()`.
- Dependencies: `module_fw.h`, firmware loader (`request_firmware_direct()`), SFP EEPROM access via `get_module_eeprom_by_page`, device reset support, devlink split-port attributes, netdev socket-private tracking, workqueues, and CMIS update helper `ethtool_cmis_fw_update()`.
- Integration role: provides the netlink-native module-management path, including long-running asynchronous firmware updates tied to a requesting netlink socket for unicast progress messages.
- Risks: flashing is heavily gated: module-specific support, device down state, no concurrent flash, no split port, reset support required. Lifetime handling is delicate: work items hold netdev refs, track per-socket closure, and manipulate `module_fw_flash_in_progress`. Any bug here can strand the busy flag or leak work/list entries.
- Study notes: the file has two distinct modes. The power-mode path is a normal ethnl request. The flash path is an action command with async worker and custom notification protocol.

## `sources/bpf-next/net/ethtool/module_fw.h`
- Purpose: shared declarations for module firmware flashing state and notification plumbing.
- Important symbols: `struct ethnl_module_fw_flash_ntf_params`, `struct ethtool_module_fw_flash_params`, `struct ethtool_cmis_fw_update_params`, `struct ethtool_module_fw_flash`, plus declarations for notification helpers and `ethtool_cmis_fw_update()`.
- Dependencies: `uapi/linux/ethtool.h` for userspace-visible constants and `netlink.h` for socket-private types.
- Integration role: contract layer between `module.c` and the CMIS update implementation elsewhere. It packages per-request metadata, firmware pointer, and workqueue state.
- Risks: tiny but central header; field semantics matter for lifetime and notification routing, especially `closed_sock`, `portid`, and `seq`.
- Study notes: read together with `module.c`; on its own this header mostly defines the async flash work item shape.

## `sources/bpf-next/net/ethtool/mse.c`
- Purpose: generic-netlink GET handler for PHY MSE snapshots and capabilities.
- Important symbols: `mse_prepare_data()` locks the PHY, checks `get_mse_capability` / `get_mse_snapshot`, and fills `phy_mse_capability` plus dynamically allocated `snapshots`. `mse_get_channels()` prioritizes per-channel A-D, then worst-channel, then link-wide snapshots. `mse_fill_reply()` serializes capabilities and per-channel nested attributes.
- Dependencies: PHY driver hooks, `ethnl_req_get_phydev()`, and PHY-aware netlink header policy.
- Integration role: per-PHY telemetry endpoint, exposed through the shared ethnl per-PHY dump/get infrastructure.
- Risks: snapshot allocation is fixed to 4 entries because channels A-D are the maximum explicit channel set; priority fallback means reply shape changes by PHY capability. Callers must not assume all channel nests appear together.
- Study notes: good example of a read-only per-PHY ethnl command with dynamic nested reply content and explicit cleanup hook.

## `sources/bpf-next/net/ethtool/netlink.c`
- Purpose: core generic-netlink infrastructure for ethtool. It registers the family, parses common headers, dispatches GET/SET/ACT commands, runs per-device/per-PHY dump flows, and sends multicast notifications.
- Important symbols: `ethtool_genl_family`, header policies, `ethnl_parse_header_dev_get()`, `ethnl_ops_begin()/complete()`, unified handlers `ethnl_default_doit()`, `_dumpit()`, `_start()`, `_done()`, `_set_doit()`, per-PHY dump variants, notification path `ethnl_notify()` / `ethtool_notify()`, and operation tables `ethnl_default_requests[]`, `ethtool_genl_ops[]`, `ethnl_default_notify_ops[]`.
- Dependencies: `netlink.h`, `module_fw.h`, many per-command request-op instances, PM runtime, RTNL/netdev ops locking, `genetlink`, socket private storage, netdevice notifier chain.
- Integration role: this is the modern ethtool control-plane backbone. Individual files like `linkmodes.c` plug into it through `struct ethnl_request_ops`, while legacy ioctl code can still reuse its notification path.
- Risks: generic infrastructure means small mistakes propagate widely. Key sensitive areas are lock/refcount lifetimes across parse, dump iteration, and notifications; `cfg_pending` swap in `ethnl_default_set_doit()`; and asymmetry between GET and notification paths. The notifier blocks interface-up during module flashing.
- Study notes: understand the architecture here before reading individual command handlers. The repeated request-op pattern is the organizing principle for the whole `net/ethtool` netlink subtree.

## `sources/bpf-next/net/ethtool/netlink.h`
- Purpose: shared declarations and inline helpers for the ethtool generic-netlink subsystem.
- Important symbols: header parse/fill APIs, notify APIs, `ethnl_req_info`, `ethnl_reply_data`, `ethnl_request_ops`, socket-private types, update helpers (`ethnl_update_u32/u8/bool/binary/bitfield32`), reply-header sizing, and the large set of `extern` request-op/policy declarations.
- Dependencies: `linux/ethtool_netlink.h`, `netdevice.h`, `genetlink.h`, and `sock.h`.
- Integration role: public internal interface for all `net/ethtool/*.c` netlink handlers. It standardizes request/reply structure layout and mutation helpers.
- Risks: the inline update helpers quietly drive most SET semantics; misuse can produce partial updates or stale `mod` tracking. `ethnl_reply_header_size()` is intentionally an upper bound and must stay aligned with `ethnl_fill_reply_header()`.
- Study notes: `struct ethnl_request_ops` is the key abstraction. Almost every handler file is just an instance of this interface plus a policy array.

## `sources/bpf-next/net/ethtool/pause.c`
- Purpose: generic-netlink GET/SET support for pause parameters and optional pause statistics, including MM-aware stat source selection.
- Important symbols: `pause_parse_request()` accepts optional `ETHTOOL_A_PAUSE_STATS_SRC` only when `ETHTOOL_FLAG_STATS` is set. `pause_prepare_data()` fetches pause params and optional stats. `pause_put_stats()` serializes stats. `ethnl_set_pause()` mutates `autoneg`, `rx_pause`, and `tx_pause`.
- Dependencies: `get_pauseparam`, optional `get_pause_stats`, and `__ethtool_dev_mm_supported()` when the user requests eMAC/pMAC-specific stats.
- Integration role: standard ethnl request-op implementation with both GET and SET and notification `ETHTOOL_MSG_PAUSE_NTF`.
- Risks: stat source validation depends on MAC Merge support; unsupported MM devices reject eMAC/pMAC stat requests. Set path does not expose per-field validation beyond what driver `set_pauseparam()` enforces.
- Study notes: concise example of parsing a non-header request attribute into request-local state and using that state only during reply preparation.

## `sources/bpf-next/net/ethtool/phc_vclocks.c`
- Purpose: generic-netlink GET handler reporting PTP hardware clock virtual clock indices associated with a device.
- Important symbols: `phc_vclocks_prepare_data()` calls `ethtool_get_phc_vclocks()`, `phc_vclocks_fill_reply()` emits `NUM` and `INDEX`, and `phc_vclocks_cleanup_data()` frees the dynamic index array.
- Dependencies: `ethtool_get_phc_vclocks()` helper from elsewhere and standard ethnl request infrastructure.
- Integration role: simple read-only ethnl endpoint for time-sync related topology/introspection.
- Risks: returned array ownership is on this file; cleanup must match the allocator used by `ethtool_get_phc_vclocks()`. The function stores both count and pointer, so failure semantics matter.
- Study notes: one of the simplest handlers in the subset; useful as a baseline for the standard prepare/size/fill/cleanup lifecycle.

## `sources/bpf-next/net/ethtool/phy.c`
- Purpose: generic-netlink GET handler exposing PHY topology metadata for a selected PHY attached to a netdevice.
- Important symbols: `phy_prepare_data()` resolves the target PHY via `ethnl_req_get_phydev()`, looks up its topology node in `dev->link_topo->phys`, and duplicates strings for PHY name, driver name, and optional upstream/downstream SFP names. `phy_fill_reply()` emits PHY index, names, upstream type/index, and SFP names.
- Dependencies: PHY topology (`phy_link_topology`, `phy_device_node`), SFP naming helpers, and RTNL-held access to `dev->link_topo`.
- Integration role: read-only per-PHY/topology inspection endpoint layered on the ethnl per-PHY dump/get machinery.
- Risks: assumes `phydev->drv` is valid when duplicating `drv->name`; missing topology node or no PHY returns `-EOPNOTSUPP`. Memory ownership is manual via `kstrdup()` and cleanup hook.
- Study notes: complements `mse.c` and `plca.c`; all three are PHY-aware, but `phy.c` is about topology/identity rather than PHY stats or configuration.

## `sources/bpf-next/net/ethtool/plca.c`
- Purpose: generic-netlink GET/SET support for PLCA PHY configuration and GET support for PLCA status.
- Important symbols: GET cfg path uses `plca_get_cfg_prepare_data()` / `_fill_reply()`. SET path uses `plca_update_sint()` and `ethnl_set_plca()`. Status GET uses `plca_get_status_prepare_data()` / `_fill_reply()`. Policies constrain node IDs/counts and timers.
- Dependencies: global `ethtool_phy_ops` with `get_plca_cfg`, `set_plca_cfg`, and `get_plca_status`; PHY resolution through `ethnl_req_get_phydev()`.
- Integration role: per-PHY configuration/status endpoint for PLCA-capable PHYs, with `ETHTOOL_MSG_PLCA_NTF` as the configuration change notification.
- Risks: the file encodes “unset” by pre-filling signed integer fields with `0xff`; correctness depends on PHY PLCA structs using negative values as unspecified sentinels. There is no explicit `set_validate`; unsupported operations are rejected inside the set function.
- Study notes: notable for using the global `ethtool_phy_ops` rather than per-netdev `ethtool_ops`. The request is still anchored to a netdev so the PHY can be selected from topology.

## `sources/bpf-next/net/ethtool/privflags.c`
- Purpose: generic-netlink GET/SET handler for driver private flags, with named bitset encoding.
- Important symbols: `ethnl_get_priv_flags_info()` queries flag count and names from `get_sset_count()`/`get_strings()`, then clamps usable count to 32 because `get_priv_flags()` returns `u32`. `privflags_prepare_data()`, `privflags_reply_size()`, and `privflags_fill_reply()` implement GET. `ethnl_set_privflags()` parses compact or named bitsets and calls `set_priv_flags()`.
- Dependencies: `bitset.h`, `get_priv_flags` / `set_priv_flags`, and string-set support from drivers.
- Integration role: netlink-native replacement for private-flag introspection and mutation, with `ETHTOOL_MSG_PRIVFLAGS_NTF` notifications.
- Risks: the explicit 32-bit clamp means a driver may expose more names than can be mutated/read via `get_priv_flags()`, and the file warns once about that mismatch. Non-compact updates may require allocating the names array for attribute-name resolution.
- Study notes: this is a good file to study named bitset handling in ethnl, especially how kernel-side helpers bridge between raw `u32` storage and netlink bitset encodings.
