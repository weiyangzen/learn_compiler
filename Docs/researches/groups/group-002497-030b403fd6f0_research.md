## `sources/bpf-next/drivers/net/ethernet/intel/ice/ice_dpll.c`
- Purpose: implements ICE driver integration with the Linux `dpll` subsystem for clock/DPLL control, exposing EEC/PPS devices plus input, output, recovered-clock, and software-muxed SMA/U.FL pins.
- Important symbols/config:
  - `enum ice_dpll_pin_type` splits direct inputs/outputs, recovered clocks, and software wrapper pins.
  - Callback families such as `ice_dpll_input_ops`, `ice_dpll_output_ops`, `ice_dpll_pin_sma_ops`, `ice_dpll_pin_ufl_ops`, `ice_dpll_rclk_ops`, `ice_dpll_ops`, `ice_dpll_pom_ops`.
  - Device-specific constants/macros encode pin numbering, TLV parsing, esync defaults, periodic monitor cadence, and E810/E825 quirks.
  - `ice_dpll_periodic_work()` polls hardware state, phase offsets, and emits `dpll_*_change_ntf()` notifications.
- Dependencies: heavy use of ICE adminq/CGU helpers (`ice_aq_*`, `ice_get_cgu_state`, `ice_read_sma_ctrl`, `ice_tspll_cfg_*`), Linux `dpll` core/netlink APIs, `fwnode` lookup/notifier support, and kernel workqueue/kthread infrastructure.
- Integration role:
  - Translates netlink-facing `dpll` operations into CGU register/adminq operations.
  - Maintains cached SW state (`freq`, `flags`, `phase_adjust`, `phase_offset`, active input, priorities) under `pf->dplls.lock`.
  - Handles two hardware families differently: E810 uses on-device CGU pin registration; E825 recovered clocks can depend on firmware-described parent pins and asynchronous notifier registration.
- Risks:
  - Complex state caching: many getters return cached fields and rely on prior `ice_dpll_pin_state_update()` refreshes.
  - Software pin routing is coupled: changing SMA/U.FL direction/state can silently affect the paired connector, hence explicit peer notifications.
  - Init/deinit/error paths are large and highly branched; leaks or stale registrations are easy failure points.
  - Generic fallback (`pf->dplls.generic`) changes pin semantics if firmware-reported counts do not match known layouts.
  - Periodic polling disables itself after repeated acquisition failures (`ICE_CGU_STATE_ACQ_ERR_THRESHOLD`), so recovery depends on higher-level reinit/reset.
- Study notes: read in this order: init paths (`ice_dpll_init_*`), pin-info builders (`ice_dpll_init_info_*`), DPLL/pin ops tables, then periodic update/notification flow. The reference-sync TLV parsing and SW-pin mux handling are the most hardware-specific parts.

## `sources/bpf-next/drivers/net/ethernet/intel/ice/ice_dpll.h`
- Purpose: declares the DPLL-side data model shared by the ICE driver and conditionally exposes `ice_dpll_init()` / `ice_dpll_deinit()`.
- Important symbols/config:
  - `enum ice_dpll_pin_sw` defines the two software-controlled connector slots.
  - `struct ice_dpll_pin` stores the Linux `dpll_pin`, ICE-local indices/state, parent relationships, cached frequency/phase data, SW routing links (`input`/`output`), and notifier/fwnode state.
  - `struct ice_dpll` stores one DPLL device’s cached state, active input tracking, priority table, and registered ops.
  - `struct ice_dplls` is the PF-wide container: worker state, arrays of input/output pins, SW pins, recovered-clock pin, counters, phase limits, and feature flags.
  - `CONFIG_PTP_1588_CLOCK` gates the whole feature; stubs become no-ops when disabled.
- Dependencies: includes `ice.h`; relies on Linux `dpll`, workqueue, mutex, completion, and firmware-node types through transitive headers.
- Integration role: provides the in-memory contract that `ice_dpll.c` populates and the PF embeds.
- Risks:
  - The register/mask macros after the header guard (`ICE_CGU_R10`, `ICE_CGU_R11`, etc.) are outside `#ifndef _ICE_DPLL_H_`; they still work but leak beyond the guard and are unusual enough to deserve scrutiny.
  - `ICE_DPLL_RCLK_NUM_MAX` hard-caps parent arrays at 4, so callers must respect firmware/hardware limits.
- Study notes: map fields here directly to the update paths in `ice_dpll.c`; most of the file is schema, not behavior.

## `sources/bpf-next/drivers/net/ethernet/intel/ice/ice_eswitch.c`
- Purpose: manages ICE eswitch mode transitions and representor lifecycle, and provides the basic datapath hooks used in switchdev mode.
- Important symbols/config:
  - `ice_eswitch_mode_set()` / `ice_eswitch_mode_get()` implement devlink eswitch mode control.
  - `ice_eswitch_attach_*()` / `ice_eswitch_detach_*()` create and destroy VF/SF representors.
  - `ice_eswitch_setup_env()` / `ice_eswitch_release_env()` reconfigure the uplink VSI for switchdev.
  - `ice_eswitch_set_target_vsi()` and `ice_eswitch_get_target()` are the Tx/Rx datapath glue using metadata destination and descriptor VSI fields.
- Dependencies: `ice_repr`, `ice_eswitch_br`, `ice_fltr`, `ice_tc_lib`, devlink, xarray, metadata-dst, VSI helpers, and queue control helpers.
- Integration role:
  - Switches the PF between legacy and switchdev control planes.
  - Turns switchdev on lazily when the first representor attaches, and tears it down when the last one detaches.
  - Delegates bridge/FDB offload logic to `ice_eswitch_br_*`.
- Risks:
  - Mode changes are blocked when VFs exist, and switchdev entry is blocked when ADQ is active; callers must handle `-EOPNOTSUPP`.
  - Error unwinding in `ice_eswitch_setup_env()` restores many filter/VLAN/local-loopback settings manually.
  - Representor identity follows `vsi_num`; `ice_eswitch_update_repr()` can rekey the xarray when the VSI number changes.
  - Some locking assumptions are external: VF attach/detach uses `devl_lock`, while SF paths do not here.
- Study notes: separate control-plane mode switching from runtime activation: setting devlink mode alone does not enable switchdev until representors are attached.

## `sources/bpf-next/drivers/net/ethernet/intel/ice/ice_eswitch.h`
- Purpose: public interface for ICE switchdev/eswitch support, with compile-time stubs when `CONFIG_ICE_SWITCHDEV` is off.
- Important symbols/config:
  - Declares attach/detach, mode control, representor update, queue control, VSI configuration, and datapath helper APIs.
  - `#ifdef CONFIG_ICE_SWITCHDEV` cleanly hides the implementation from non-switchdev builds.
- Dependencies: `net/devlink.h`, `devlink/port.h`, and ICE core types from transitive headers.
- Integration role: the rest of the driver can call these helpers without scattering `#ifdef`s.
- Risks:
  - The stub `ice_eswitch_mode_get()` returns `DEVLINK_ESWITCH_MODE_LEGACY` as the function return code instead of storing it in `*mode`; that likely works only because the legacy enum value is `0`, but it leaves the output parameter untouched.
  - Stub `ice_eswitch_port_start_xmit()` always returns `NETDEV_TX_BUSY`, so accidental use in non-switchdev builds would be problematic.
- Study notes: compare stub semantics carefully when tracing call sites; not all stubs preserve output-parameter behavior.

## `sources/bpf-next/drivers/net/ethernet/intel/ice/ice_eswitch_br.c`
- Purpose: implements bridge offloads for ICE switchdev mode: bridge membership, VLAN bookkeeping, FDB learning/offload, and periodic ageing.
- Important symbols/config:
  - `ice_fdb_ht_params` defines the rhashtable keying on `(MAC, VID)`.
  - `ice_eswitch_br_flow_create()` builds two hardware rules per FDB entry: a forwarding rule and a guard rule.
  - `ice_eswitch_br_switchdev_event()` and `ice_eswitch_br_event_blocking()` connect switchdev notifier events to asynchronous work and blocking VLAN/bridge operations.
  - `ice_eswitch_br_update_work()` ages non-user FDB entries every second.
- Dependencies: bridge/switchdev notifiers, xarray, rhashtable, workqueues, ICE advanced switch rule APIs, VLAN/VSI helpers, representor helpers, and tracing.
- Integration role:
  - Maintains one software bridge model per eswitch (`ice_esw_br_offloads->bridge`).
  - Maps bridge events into ICE hardware filters and keeps per-port VLAN/FDB state.
  - Handles both uplink ports and representor ports, including LAG uplink discovery.
- Risks:
  - Only one bridge is supported per eswitch; attempts to span multiple bridges return `-EOPNOTSUPP`.
  - VLAN handling has special semantics: VLAN 1 is treated as the “untagged” control case, and PVID+UNTAGGED are only supported together.
  - Adding a PVID flushes existing port VLANs/FDB implications, so reconfiguration is disruptive.
  - Much of the work is deferred to a workqueue and later synchronized with RTNL; ordering bugs would surface here first.
  - Ageing only removes dynamically learned entries; user-added entries are preserved.
- Study notes: follow the lifecycle `bridge create/get -> port link -> VLAN add -> FDB add -> flow install -> ageing/delete`. The guard rule is important: it constrains traffic so forwarded packets do not bypass source checks.

## `sources/bpf-next/drivers/net/ethernet/intel/ice/ice_eswitch_br.h`
- Purpose: defines the bridge-offload data structures shared by `ice_eswitch_br.c` and the rest of the eswitch code.
- Important symbols/config:
  - `struct ice_esw_br_fdb_entry`, `struct ice_esw_br_flow`, `struct ice_esw_br_port`, `struct ice_esw_br`, and `struct ice_esw_br_offloads` are the core state holders.
  - Flag enums encode user-added FDB entries and bridge VLAN-filtering state.
  - Helper macros (`ice_nb_to_br_offloads`, `ice_work_to_br_offloads`, `ice_work_to_fdb_work`) simplify notifier/workqueue container recovery.
  - `ice_eswitch_br_is_vid_valid()` treats VID `1` as a special non-offloaded trunk/untagged case.
- Dependencies: `linux/rhashtable.h`, `linux/workqueue.h`, and ICE/netdevice types from other headers.
- Integration role: provides the schema for bridge/FDB/VLAN state managed by `ice_eswitch_br.c`.
- Risks:
  - VLAN semantics are intentionally non-obvious because `VID 1` is overloaded for bridge untagged behavior.
  - `ice_esw_br_port` stores both `vsi_idx` and `repr_id`; callers must keep them in sync with representor/VSI updates.
- Study notes: this file is the structural map for the bridge module; read it before the implementation to understand how xarrays, hash tables, and periodic work relate.
