## `sources/bpf-next/drivers/net/phy/phy-core.c`
- Purpose: low-level phylib utility layer for stringification, autoneg result resolution, DT-derived PHY policy, MMD access, register modify helpers, and paged-register access.
- Important symbols/config: `phy_speed_to_str`, `phy_duplex_to_str`, `phy_rate_matching_to_str`; `phy_fix_phy_mode_for_mac_delays` for RGMII delay normalization; `phy_interface_num_ports`; `phy_set_max_speed` plus `of_set_phy_supported`, `of_set_phy_eee_broken`, `of_set_phy_timing_role`; `phy_resolve_aneg_linkmode`, `phy_check_downshift`; `mmd_phy_read/write`, `phy_*_mmd`, `phy_modify*_mmd`, `phy_select_page`/`phy_restore_page`.
- Dependencies: `phy-caps.h` for capability lookup/clamping; MDIO core helpers like `__mdiobus_*`; optional OF parsing via `CONFIG_OF_MDIO`; driver callbacks `read_mmd`, `write_mmd`, `read_page`, `write_page`.
- Integration role: shared implementation used by higher-level state/config code in `phy.c` and `phy_device.c`; exports many symbols for PHY drivers and other net code.
- Risks: speed/string tables are tightly coupled to ethtool enums via `BUILD_BUG_ON_MSG`; MMD bounds checks/comments should be read carefully when using devad/regnum edge values; page helpers require strict save/restore pairing to avoid leaving the PHY on the wrong page.
- Study notes: this is the main helper file for “do one MDIO thing safely”; the locked vs unlocked naming convention (`phy_*` vs `__phy_*`) is important.

## `sources/bpf-next/drivers/net/phy/phy.c`
- Purpose: runtime PHY control plane for status reporting, ioctl/ethtool entry points, state-machine scheduling, autoneg start/restart, PLCA, cable tests, loopback, EEE, WoL, and interrupt handling.
- Important symbols/config: `phy_print_status`; `phy_mii_ioctl`/`phy_do_ioctl*`; `phy_trigger_machine`, `_phy_state_machine`, `phy_state_machine`; `phy_start_aneg`, `phy_config_aneg`, `phy_speed_down/up`; PLCA getters/setters; `phy_start_cable_test*`; `phy_loopback`; EEE helpers like `phy_init_eee`, `phy_ethtool_get/set_eee`; WoL and link-ksettings wrappers.
- Dependencies: driver ops on `phydev->drv`; generic helpers from `genphy*`; ethtool/netlink cable-test and extack infrastructure; workqueues; MDIO accessors; PM wakeup handling in IRQ path.
- Integration role: this is the user-facing and stateful half of phylib, bridging netdevice/ethtool/ioctl requests to PHY driver operations and the periodic/event-driven state machine.
- Risks: several paths depend on holding `phydev->lock`; `phy_mii_ioctl` explicitly bypasses normal PHYCONTROL/state assumptions and mutates hardware/state directly; async `phy_speed_down(..., false)` has a suspend/wakeup caveat documented in-code; cable tests temporarily force link-down semantics.
- Study notes: follow `_phy_state_machine()` to understand normal link lifecycle, then `phy_ethtool_ksettings_set()` and `phy_mii_ioctl()` for user-triggered reconfiguration behavior.

## `sources/bpf-next/drivers/net/phy/phy_caps.c`
- Purpose: canonical mapping layer between ethtool linkmode bitsets and phylib speed/duplex capability records.
- Important symbols/config: static `link_caps[__LINK_CAPA_MAX]`; init-time `phy_caps_init`; lookup helpers `phy_caps_lookup*`; converters `phy_caps_linkmode_max_speed`, `phy_caps_valid`, `phy_caps_linkmodes`, `phy_caps_from_interface`, `phy_caps_medium_get_supported`, `phy_caps_mediums_from_linkmodes`.
- Dependencies: `link_mode_params` from ethtool core, `linkmode_*` bitmap helpers, PHY interface enums.
- Integration role: used across phylib for advertisement clamping, autoneg result resolution, supported-speed enumeration, port medium filtering, and interface capability derivation.
- Risks: this table must track new ethtool speeds/linkmodes; `phy_caps_init()` intentionally fails boot-time init on unexpected speed metadata, so it is a maintenance choke point.
- Study notes: descending lookups mean “fastest common mode”; ascending reverse lookup means “slowest usable mode”, which explains its use in speed-down paths.

## `sources/bpf-next/drivers/net/phy/phy_device.c`
- Purpose: lifecycle backbone for PHY devices: discovery, ID probing, registration, probe/remove, attach/detach, PM, fixups, generic PHY support, sysfs, LEDs, SFP, port modeling, and module init/exit.
- Important symbols/config: init-time feature masks like `phy_basic_features`, `phy_gbit_features`, `phy_eee_cap*`; fixup registry `phy_register_fixup_*`; discovery/creation `get_phy_device`, `phy_device_create`, `phy_device_register/remove`; attach flow `phy_connect*`, `phy_attach_direct`, `phy_detach`; probe flow `phy_probe`; generic drivers `genphy_driver`, `genphy_c45_driver`; generic helpers `genphy_*`; module setup `phy_init`/`phy_exit`.
- Dependencies: MDIO bus/class registration; DT/ACPI/fwnode APIs; SFP bus integration; PHY LED and trigger subsystems; link topology tracking; PSE and timestamping hooks; many generic Clause 22/45 helpers.
- Integration role: this file effectively instantiates phylib as a kernel subsystem and defines most exported driver-facing APIs for creating, attaching, and operating PHYs.
- Risks: attach/detach paths have nontrivial module/device refcount ownership; PM logic depends on correct state-machine usage and IRQ suspend flags; Clause 22 probing can intentionally fall back to Clause 45 when ID `0` is returned; port/SFP/LED setup introduces multiple cleanup/error paths.
- Study notes: `phy_probe()` is the best single walkthrough of PHY initialization policy; `phy_attach_direct()` shows how generic-driver fallback, supported-mode setup, sysfs links, and runtime PM all meet.

## `sources/bpf-next/drivers/net/phy/phy_led_triggers.c`
- Purpose: register per-PHY LED triggers for link presence and negotiated speed.
- Important symbols/config: `phy_led_triggers_register`, `phy_led_triggers_unregister`, `phy_led_trigger_change_speed`; helper mapping from speed to `struct phy_led_trigger`; trigger names are formatted as `bus:addr:suffix`.
- Dependencies: LED trigger subsystem, `phy_supported_speeds()`, `phy_speed_to_str()`, and `phy->attached_dev` for diagnostics.
- Integration role: called from PHY probe/remove and from link up/down paths so userspace or LED consumers can bind LEDs to PHY link/speed state.
- Risks: if the current negotiated speed has no registered trigger, the code logs an alert and falls back to no-link trigger state; allocation/registration is multi-step and cleanup-sensitive.
- Study notes: trigger set is driven from current supported speeds, not from a fixed speed list, so capability changes directly shape exposed LED trigger names.

## `sources/bpf-next/drivers/net/phy/phy_link_topology.c`
- Purpose: maintain a per-netdevice registry of PHY devices that are directly or indirectly part of the link path.
- Important symbols/config: on-demand allocator `netdev_alloc_phy_link_topology`; mutators `phy_link_topo_add_phy` and `phy_link_topo_del_phy`; xarray `topo->phys`; stable `phy->phyindex` reuse.
- Dependencies: `struct net_device::link_topo`, xarray allocation helpers, upstream classification via `enum phy_upstream`, optional SFP parent tracking through `phy_on_sfp()`.
- Integration role: used by attach/SFP paths in `phy_device.c` to model upstream MAC PHYs and chained PHYs behind an SFP/module topology.
- Risks: no teardown helper is shown in this subset, so lifetime management is elsewhere; add-path behavior differs for upstream MAC vs upstream PHY and rejects unknown upstream types.
- Study notes: the preserved `phyindex` is the notable ABI-like property here, allowing a PHY to leave and later re-enter topology without index churn.

## `sources/bpf-next/drivers/net/phy/phy_package.c`
- Purpose: shared-state support for multi-PHY packages, including package-relative register access and package-scoped private storage.
- Important symbols/config: private `struct phy_package_shared`; accessors `phy_package_get_node`, `phy_package_get_priv`; package-relative IO `__phy_package_read/write` and `__phy_package_read/write_mmd`; once-only flags `phy_package_init_once`, `phy_package_probe_once`; membership APIs `phy_package_join`, `of_phy_package_join`, `phy_package_leave`, and devm variants.
- Dependencies: `mii_bus->shared[]` and `shared_lock`; OF parent node parsing for `ethernet-phy-package`; MMD helpers from `phy-core.c`.
- Integration role: gives PHY drivers a safe way to coordinate siblings in a multi-port package and access shared/global registers through a chosen base address.
- Risks: shared `priv` is explicitly caller-synchronized; package-relative helpers assume the whole package uses the same Clause 22 vs Clause 45 access model; `base_addr` bounds are enforced but offset misuse still surfaces as IO errors.
- Study notes: `phy_package_join()` keys purely by bus-local base address, so all package members must use the same cookie and `priv_size`.

## `sources/bpf-next/drivers/net/phy/phy_port.c`
- Purpose: allocate, parse, and normalize `struct phy_port` objects describing physical/media-side ports of a PHY.
- Important symbols/config: `phy_port_alloc`, `phy_port_destroy`, `phy_of_parse_port`, `phy_port_update_supported`, `phy_port_restrict_mediums`, `phy_port_get_type`.
- Dependencies: firmware properties `media` and optional `pairs`; ethtool medium enums; `phy_caps_medium_get_supported`, `phy_caps_from_interface`, and `phy_caps_linkmodes`.
- Integration role: supports the newer multi-port/media-model used by `phy_device.c` for DT-defined MDI ports, SFP-facing MII ports, and aggregate supported-mode calculation.
- Risks: parser is strict about valid BaseT pair counts (`1/2/4`) and rejects `pairs` on non-BaseT media; support derivation changes depending on whether mediums were defined or only interface bitmaps are available.
- Study notes: `phy_port_update_supported()` is the key normalization step; it merges existing explicit `supported` bits with medium/pair restrictions instead of blindly overwriting them.

## `sources/bpf-next/drivers/net/phy/phylib-internal.h`
- Purpose: internal cross-file header for phylib-private declarations not meant as the public driver API surface.
- Important symbols/config: externs for `mdio_bus_type` and `mdio_bus_class`; helper prototypes for supported-speed enumeration, OF-based PHY policy setup, speed-down/downshift helpers, MDIO device register/unregister, and `genphy_c45_read_eee_adv`.
- Dependencies: forward declarations only; this header binds implementation units like `phy.c`, `phy-core.c`, and `phy_device.c`.
- Integration role: keeps private subsystem seams out of the public header while still sharing necessary declarations inside `drivers/net/phy/`.
- Risks: purely declarative, but any prototype drift would break internal call sites; its small size highlights which helpers are intentionally private versus exported.
- Study notes: if a symbol appears here instead of `phylib.h`, it is meant for phylib internals rather than general PHY driver consumption.

## `sources/bpf-next/drivers/net/phy/phylib.h`
- Purpose: small public phylib helper header for PHY-package operations and raw MMD/package register access.
- Important symbols/config: package APIs `phy_package_*`, `devm_*`, package-relative MMD/register accessors, and `mmd_phy_read/write`.
- Dependencies: implemented by `phy_package.c` and `phy-core.c`; relies on caller already having kernel type context for `u32`, `u16`, `size_t`, and device structs.
- Integration role: exposes reusable helper APIs to PHY drivers that need shared package state or direct MMD access outside the rest of phylib internals.
- Risks: these are low-level helpers; locking and calling-context rules come from the underlying MDIO helpers rather than this header.
- Study notes: this header is intentionally narrow, which makes it a good index of phylib functionality explicitly offered to external PHY-driver code in this subset.
