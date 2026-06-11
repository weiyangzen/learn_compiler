## `sources/bpf-next/include/linux/pgtable.h`
- Purpose: generic Linux MM page-table API layer. It defines architecture-neutral helpers, fallback implementations, and contracts for page-table walking, entry updates, TLB interaction, huge mappings, soft-dirty, PFN mapping, zero page, and page-table batching.
- Important symbols/config: `PMD_ORDER`/`PUD_ORDER`; index/walk helpers like `pte_index()`, `pmd_offset()`, `pgd_offset()`; batch APIs such as `set_ptes()`, `clear_ptes()`, `modify_prot_*_ptes()`; lazy MMU APIs gated by `CONFIG_ARCH_HAS_LAZY_MMU_MODE`; THP/huge helpers under `CONFIG_TRANSPARENT_HUGEPAGE`; numerous `__HAVE_ARCH_*` override points and `BUILD_BUG()` stubs.
- Dependencies/integration: depends heavily on `asm/pgtable.h` for types and arch primitives (`pte_t`, `set_pte()`, `pmd_*`, `pgprot_*`, TLB flush helpers). Generic MM, rmap, GUP, vmalloc/ioremap, swap, and page-table checking code consume these helpers.
- Risks: correctness depends on subtle locking/context rules called out in comments: page-table lock ownership, `rcu_read_unlock()` in `pte_unmap()`, interrupt-context restrictions for lazy MMU mode, and atomicity assumptions for lockless readers. Many fallbacks silently no-op or return defaults unless the arch overrides them, so missing arch support can compile but misbehave semantically.
- Study notes: read this as a contract file, not an implementation file. The repeated pattern is “generic fallback unless arch defines stronger semantics”; the key learning axis is which helpers are safe for batching, huge mappings, and lockless access.

## `sources/bpf-next/include/linux/pgtable_api.h`
- Purpose: compatibility/aggregation header that simply re-exports `linux/pgtable.h`.
- Important symbols/config: no symbols beyond the include itself.
- Dependencies/integration: any user including `pgtable_api.h` gets the full generic page-table API surface from `pgtable.h`.
- Risks/study notes: no local logic; only relevant if include layering or include-name stability matters.

## `sources/bpf-next/include/linux/phonet.h`
- Purpose: kernel-side interface definitions for Phonet sockets/ioctl handling.
- Important symbols/config: `SIOCPNGAUTOCONF` ioctl number; `struct if_phonet_autoconf`; `struct if_phonet_req`; convenience alias `ifr_phonet_autoconf`.
- Dependencies/integration: builds on UAPI definitions from `uapi/linux/phonet.h`; intended to be shared by kernel networking code that services device ioctls for Phonet.
- Risks/study notes: fixed-size interface name buffer (`16`) mirrors legacy `ifreq` style layouts, so ABI layout stability matters more than extensibility.

## `sources/bpf-next/include/linux/phy.h`
- Purpose: core PHYLIB header for Ethernet PHY discovery, bus management, device state, driver callbacks, MMD access, ethtool/EEE/PLCA/LED/cable-test support, and generic helpers.
- Important symbols/config: `phy_interface_t` enum and bitmap helpers; `struct mii_bus`, `struct phy_device`, `struct phy_driver`; state machine enum `phy_state`; MDIO/PHY access helpers like `phy_read()`, `phy_write()`, `phy_modify_*()`; many feature flags (`PHY_POLL`, `PHY_MAC_INTERRUPT`, `PHY_F_*`).
- Dependencies/integration: ties together MDIO (`linux/mdio.h`), ethtool linkmode state, netdevices, SFP/phylink, LED triggers, PTP timestamping, MACsec, PLCA, and cable diagnostics. It is the main contract between PHY core and individual PHY drivers.
- Risks: large callback surface means partial driver implementations are common; many capabilities are optional and mode-dependent. Locking/context rules are important: unlocked `__phy_*` helpers require MDIO bus lock, and blocking bus ops must not run in interrupt context.
- Study notes: separate mental models help: `mii_bus` for transport, `phy_device` for runtime instance/state, `phy_driver` for hardware behavior. The modern additions here are notable: MSE diagnostics, PLCA, PHY LEDs, topology, and richer stats hooks.

## `sources/bpf-next/include/linux/phy/omap_control_phy.h`
- Purpose: TI OMAP control-module PHY helper API and register/bit definitions.
- Important symbols/config: `enum omap_control_phy_type`, `struct omap_control_phy`, USB mode enum `omap_control_usb_mode`, and register bit masks such as `OMAP_CTRL_DEV_*`, `OMAP_CTRL_PIPE3_*`, `OMAP_CTRL_USB2_PHY_PD`.
- Dependencies/integration: consumers call `omap_control_phy_power()`, `omap_control_usb_set_mode()`, and `omap_control_pcie_pcs()` when `CONFIG_OMAP_CONTROL_PHY` is enabled; otherwise stubs compile away.
- Risks/study notes: register fields are SoC-specific and easy to misuse across OMAP generations; the split between `USB2`, `DRA7USB2`, and `AM437USB2` types is important for power semantics.

## `sources/bpf-next/include/linux/phy/omap_usb.h`
- Purpose: small OMAP USB2 PHY helper header.
- Important symbols/config: `phy_to_omapusb()` cast macro and `omap_usb2_set_comparator()`.
- Dependencies/integration: depends on generic PHY companion support via `linux/usb/phy_companion.h`; exposes one comparator-registration hook when `CONFIG_OMAP_USB2` is built.
- Risks/study notes: disabled-config behavior is explicit `-ENODEV`, so callers should handle optional hardware cleanly.

## `sources/bpf-next/include/linux/phy/pcie.h`
- Purpose: defines generic PCIe PHY submode constants.
- Important symbols/config: `PHY_MODE_PCIE_RC`, `PHY_MODE_PCIE_EP`, `PHY_MODE_PCIE_BIFURCATION`.
- Dependencies/integration: these values are intended to be used with generic PHY mode-setting APIs as submodes layered on `PHY_MODE_PCIE`.
- Risks/study notes: raw integer constants rather than an enum suggest ABI-style sharing across drivers; collisions matter if reused elsewhere.

## `sources/bpf-next/include/linux/phy/phy-common-props.h`
- Purpose: declarations for parsing generic PHY polarity properties from firmware nodes.
- Important symbols/config: `phy_get_rx_polarity()`, `phy_get_tx_polarity()`, and manual variants; includes DT binding constants from `dt-bindings/phy/phy.h`.
- Dependencies/integration: meant for PHY drivers consuming firmware properties via `struct fwnode_handle`.
- Risks/study notes: all functions are `__must_check`, which signals that polarity parsing failures are expected to affect bring-up correctness and should not be ignored.

## `sources/bpf-next/include/linux/phy/phy-dp.h`
- Purpose: defines DisplayPort PHY submodes and configuration payload.
- Important symbols/config: `PHY_SUBMODE_DP`, `PHY_SUBMODE_EDP`, and `struct phy_configure_opts_dp` with `link_rate`, `lanes`, per-lane `voltage[]`/`pre[]`, plus `ssc` and `set_*` bitfields.
- Dependencies/integration: consumed through generic PHY `configure`/`validate` operations when `PHY_MODE_DP` is selected.
- Risks/study notes: the `set_rate`/`set_lanes`/`set_voltages` flags imply partial reconfiguration support; callers must not assume every field is always applied.

## `sources/bpf-next/include/linux/phy/phy-hdmi.h`
- Purpose: HDMI PHY configuration payload.
- Important symbols/config: `enum phy_hdmi_mode` (`TMDS`, `FRL`) and `struct phy_configure_opts_hdmi` with `bpc` plus a union of TMDS character rate or FRL lane/rate parameters.
- Dependencies/integration: intended for generic PHY configuration paths under `PHY_MODE_HDMI`.
- Risks/study notes: the union makes mode interpretation external; callers and providers must agree out-of-band whether TMDS or FRL is active.

## `sources/bpf-next/include/linux/phy/phy-lvds.h`
- Purpose: LVDS PHY configuration payload.
- Important symbols/config: `struct phy_configure_opts_lvds` with `bits_per_lane_and_dclk_cycle`, `differential_clk_rate`, `lanes`, and `is_slave`.
- Dependencies/integration: passed through generic PHY configure/validate hooks for LVDS-capable providers.
- Risks/study notes: `is_slave` encodes dual-link topology semantics; that matters for master/slave pairing and lane interpretation.

## `sources/bpf-next/include/linux/phy/phy-mipi-dphy.h`
- Purpose: detailed configuration structure and helper declarations for MIPI D-PHY timing.
- Important symbols/config: `struct phy_configure_opts_mipi_dphy` contains nearly all D-PHY timing knobs (`clk_*`, `hs_*`, `ta_*`, `wakeup`, clock rates, lanes); helper APIs `phy_mipi_dphy_get_default_config*()` and `phy_mipi_dphy_config_validate()`.
- Dependencies/integration: this is the timing contract used by generic PHY consumers/providers for `PHY_MODE_MIPI_DPHY`.
- Risks: many fields have spec-derived min/max relationships rather than independent ranges, so validation matters. Units vary between ps, us, UI, Hz, and lane counts, making caller mistakes easy.
- Study notes: this header is unusually self-documenting; the comments encode the important spec constraints even without implementation.

## `sources/bpf-next/include/linux/phy/phy-sun4i-usb.h`
- Purpose: Allwinner sun4i USB PHY-specific helper declaration.
- Important symbols/config: `sun4i_usb_phy_set_squelch_detect(struct phy *phy, bool enabled)`.
- Dependencies/integration: includes generic PHY header and exposes a single tuning hook for drivers needing direct control of squelch detect.
- Risks/study notes: narrow API surface suggests board/driver-specific use; it is not a generic USB PHY concept.

## `sources/bpf-next/include/linux/phy/phy.h`
- Purpose: generic PHY framework header for non-Ethernet PHY providers/consumers.
- Important symbols/config: `enum phy_mode`, `enum phy_media`, `union phy_configure_opts`, `struct phy_ops`, `struct phy`, `struct phy_provider`, plus consumer/provider APIs like `phy_get()`, `phy_create()`, `phy_init()`, `phy_power_on()`, `phy_set_mode_ext()`, `phy_configure()`, `phy_validate()`.
- Dependencies/integration: ties device-tree lookup, runtime PM, regulators, and protocol-specific config payloads (`dp`, `hdmi`, `lvds`, `mipi_dphy`) into one provider/consumer framework. Conditional stubs under `CONFIG_GENERIC_PHY` preserve buildability for consumers.
- Risks: many stub paths return `-ENOSYS`, `-ENODEV`, or `NULL` depending on API, so callers must know the exact convention. Reference counting is split across `init_count` and `power_count`, which means ordering bugs are easy in providers.
- Study notes: this is a different subsystem from PHYLIB despite the similar name. The key distinction is “generic SerDes/PHY blocks” versus Ethernet MDIO-managed PHYs.

## `sources/bpf-next/include/linux/phy/tegra/xusb.h`
- Purpose: NVIDIA Tegra XUSB pad controller and PHY helper interface.
- Important symbols/config: padctl lifetime APIs `tegra_xusb_padctl_get()/put()`, USB3/HSIC control hooks, UTMI pad power/reset helpers, companion-port lookup, sleepwalk/wake APIs, remote-wake query.
- Dependencies/integration: bridges XUSB consumers and Tegra padctl-specific implementation, using generic `struct phy` and `enum usb_device_speed`.
- Risks/study notes: interface is highly platform-specific and mixes controller-wide padctl operations with per-PHY operations; caller must keep port numbering and PHY identity aligned.

## `sources/bpf-next/include/linux/phy/ulpi_phy.h`
- Purpose: inline helper for creating/destroying a generic PHY instance for a ULPI device.
- Important symbols/config: `ulpi_phy_create()` and `ulpi_phy_destroy()`.
- Dependencies/integration: uses generic PHY framework plus ULPI device hierarchy; automatically registers a lookup named `"usb2-phy"` against the ULPI parent’s device name.
- Risks/study notes: creation is two-step and rollback-aware; failures after `phy_create()` explicitly destroy the partially created PHY. The lookup naming convention is part of the binding contract.

## `sources/bpf-next/include/linux/phy_fixed.h`
- Purpose: fixed-link PHY registration API.
- Important symbols/config: `struct fixed_phy_status`, `fixed_phy_register()`, `fixed_phy_register_100fd()`, `fixed_phy_change_carrier()`, `fixed_phy_set_link_update()`.
- Dependencies/integration: gives net drivers a PHYLIB-compatible `struct phy_device` for links without real MDIO hardware; gated by `CONFIG_FIXED_PHY`.
- Risks/study notes: stub behavior returns `ERR_PTR(-ENODEV)` when disabled, unlike many no-op stubs elsewhere. `fixed_phy_set_link_update()` indicates support for dynamic carrier simulation over an otherwise fixed setup.

## `sources/bpf-next/include/linux/phy_led_triggers.h`
- Purpose: PHY-specific LED trigger support.
- Important symbols/config: `struct phy_led_trigger`, sizing macros for trigger names, and registration/update APIs `phy_led_triggers_register()`, `phy_led_triggers_unregister()`, `phy_led_trigger_change_speed()`.
- Dependencies/integration: enabled only with `CONFIG_LED_TRIGGER_PHY`; depends on PHYLIB and LED core.
- Risks/study notes: trigger name sizing depends on `MII_BUS_ID_SIZE` and `mdio_device.addr` field width, so ABI-visible names are tightly coupled to PHYLIB structures.

## `sources/bpf-next/include/linux/phy_link_topology.h`
- Purpose: models a netdevice’s PHY topology when multiple PHYs can participate in a single link path.
- Important symbols/config: `struct phy_link_topology`, `struct phy_device_node`, `phy_link_topo_add_phy()`, `phy_link_topo_del_phy()`, `phy_link_topo_get_phy()`.
- Dependencies/integration: used with netdevices, PHYLIB, SFP, and ethtool-facing upstream descriptions (`enum phy_upstream`).
- Risks/study notes: indexing is xarray-backed and uses `next_phy_index`; topology lookups return PHY instances by stable index for userspace-facing enumeration.

## `sources/bpf-next/include/linux/phy_port.h`
- Purpose: abstraction for a physical port exposed by a PHY, including media-dependent and MII-facing ports.
- Important symbols/config: `struct phy_port`, `struct phy_port_ops`, helpers like `phy_port_alloc()`, `phy_of_parse_port()`, `phy_port_update_supported()`, `phy_port_restrict_mediums()`, and predicates `phy_port_is_copper()/is_fiber()`.
- Dependencies/integration: depends on ethtool link mode masks and PHYLIB; intended for multi-port or media-flexible PHYs.
- Risks/study notes: the model distinguishes `is_mii` versus MDI and allows generic DT-described ports to be overridden by driver logic via `not_described`; that split is important for attach callbacks in `struct phy_driver`.

## `sources/bpf-next/include/linux/phylib_stubs.h`
- Purpose: indirection layer that exposes selected PHYLIB services without hard-linking all users to full PHYLIB implementations.
- Important symbols/config: global `phylib_stubs` table with function pointers for hwtstamp and stats; inline wrappers `phy_hwtstamp_get/set()`, `phy_ethtool_get_phy_stats()`, `phy_ethtool_get_link_ext_stats()`.
- Dependencies/integration: wrappers require `ASSERT_RTNL()` because registration/unregistration of stubs is RTNL-serialized.
- Risks/study notes: runtime `NULL` `phylib_stubs` yields `-EOPNOTSUPP` or no-op behavior even when `CONFIG_PHYLIB` is enabled, so this is a dynamic availability layer, not just compile-time gating.

## `sources/bpf-next/include/linux/phylink.h`
- Purpose: phylink core API that mediates MAC, PCS, and PHY negotiation/configuration for complex Ethernet links.
- Important symbols/config: negotiation/pause/mode constants (`MLO_*`, `PHYLINK_PCS_NEG_*`, `MAC_*`); `struct phylink_link_state`, `struct phylink_config`, `struct phylink_mac_ops`, `struct phylink_pcs`, `struct phylink_pcs_ops`; lifecycle APIs like `phylink_create()`, `phylink_connect_phy()`, `phylink_start()/stop()`, ethtool/WoL/EEE helpers.
- Dependencies/integration: sits on top of PHYLIB and optional PCS drivers, consuming `phy_interface_t`, linkmode masks, SFP/fwnode data, and MAC callbacks. It is the central integration point for modern Ethernet MAC drivers.
- Risks: callback contracts are nuanced; many comments explicitly limit which `phylink_link_state` fields are valid in each callback. Incorrect separation of MAC vs PCS responsibilities, or confusing `MLO_AN_*` with `PHYLINK_PCS_NEG_*`, is a common integration hazard.
- Study notes: the long kernel-doc blocks are the real value here. Read phylink as a state-machine contract: select interface/mode, validate, configure MAC/PCS, then resolve runtime link state and pause/EEE/WoL behavior.

## `sources/bpf-next/include/linux/pid.h`
- Purpose: kernel internal PID object API, separating numeric PID values from durable kernel references.
- Important symbols/config: `struct upid`, `struct pid`, `RESERVED_PIDS`; pidfd helpers (`pidfd_pid()`, `pidfd_get_pid()`, `pidfd_prepare()`); lookup/allocation APIs (`find_pid_ns()`, `find_vpid()`, `alloc_pid()`, `free_pid()`); attachment helpers (`attach_pid()`, `change_pid()`); accessor macros and iteration macros.
- Dependencies/integration: depends on scheduler/task structures, RCU, hash/idr infrastructure, wait queues, pid namespaces, and pidfs metadata fields embedded in `struct pid`.
- Risks: concurrency and lifetime rules are critical. Comments explicitly distinguish when callers need `tasklist_lock` or `rcu_read_lock()`, and stale `task_struct` pointers must be guarded with `pid_alive()`.
- Study notes: the commentary at the top is the conceptual anchor: `struct pid` solves both PID reuse and `task_struct` lifetime cost problems. The iterator macros are subtle and worth reading carefully, especially the `PIDTYPE_PID` early-break behavior.

## `sources/bpf-next/include/linux/pid_namespace.h`
- Purpose: PID namespace state and helpers.
- Important symbols/config: `struct pid_namespace`, `MAX_PID_NS_LEVEL`, `PIDNS_ADDING`, memfd sysctl scope constants, APIs like `copy_pid_ns()`, `zap_pid_ns_processes()`, `reboot_pid_ns()`, `task_active_pid_ns()`, `pidns_is_ancestor()`.
- Dependencies/integration: ties PID namespaces to user namespaces, sysctls, nsfs/common namespace infra, workqueues, IDR allocation, and child reaper management.
- Risks/study notes: behavior is heavily config-gated (`CONFIG_PID_NS`, `CONFIG_SYSCTL`, `CONFIG_MEMFD_CREATE`). The `pidns_memfd_noexec_scope()` walk over parent namespaces shows that some policy is inherited/maximized across the namespace chain.

## `sources/bpf-next/include/linux/pid_types.h`
- Purpose: minimal shared PID type definitions.
- Important symbols/config: `enum pid_type` (`PIDTYPE_PID`, `TGID`, `PGID`, `SID`, `MAX`) and declaration of `init_pid_ns`.
- Dependencies/integration: used by PID core, task helpers, and any code needing stable classification of PID attachment kinds.
- Risks/study notes: tiny header, but enum ordering matters because arrays like `pid->tasks[PIDTYPE_MAX]` depend on it.

## `sources/bpf-next/include/linux/pidfs.h`
- Purpose: API surface for pidfs integration.
- Important symbols/config: file allocation and registration hooks like `pidfs_alloc_file()`, `pidfs_prepare_pid()`, `pidfs_add_pid()`, `pidfs_remove_pid()`, `pidfs_exit()`, `pidfs_register_pid()`, `pidfs_free_pid()`, and exported `pidfs_dentry_operations`.
- Dependencies/integration: complements the pid-related fields embedded in `struct pid` and links PID lifetime to filesystem/dentry objects and optional coredump handling.
- Risks/study notes: this header is declaration-only, so the main insight is that pidfs is tightly integrated into PID allocation/lifetime rather than being a pure consumer layer.

## `sources/bpf-next/include/linux/pim.h`
- Purpose: Protocol Independent Multicast header definitions and small helpers.
- Important symbols/config: version/type constants for PIMv1/v2, `PIM_NULL_REGISTER`, message type enum, wire header structs `pimhdr` and `pimreghdr`, helpers `pim_hdr()`, `pim_hdr_version()`, `pim_hdr_type()`, `pim_ipv4_all_pim_routers()`, and `ipmr_pimsm_enabled()`.
- Dependencies/integration: used by multicast routing/network stack code, with skbuff transport-header access and config checks for `CONFIG_IP_PIMSM_V1/V2`.
- Risks/study notes: header layout is wire-format sensitive; `type` packs both version and message type nibble, so helper accessors should be preferred over direct field interpretation.

## `sources/bpf-next/include/linux/pinctrl/consumer.h`
- Purpose: pinctrl consumer-facing API for devices and GPIO chips.
- Important symbols/config: GPIO-side helpers (`pinctrl_gpio_request()`, direction/config ops), state APIs (`pinctrl_get()`, `pinctrl_lookup_state()`, `pinctrl_select_state()`), devm variants, PM state selection helpers, and convenience wrappers like `pinctrl_get_select_default()`.
- Dependencies/integration: bridges generic devices/GPIO chips to pinctrl core and named states from `pinctrl-state.h`. Extensive `CONFIG_PINCTRL` and `CONFIG_PM` stubs preserve portability.
- Risks: stub behavior is mostly success/no-op when pinctrl is disabled, which can hide missing configuration in non-pinctrl builds. Convenience wrappers correctly unwind on failure, so callers should prefer them over open-coded sequences.
- Study notes: this is consumer API only; it models state selection, not controller registration. Named states (`default`, `init`, `sleep`, `idle`) are the key abstraction.

## `sources/bpf-next/include/linux/pinctrl/devinfo.h`
- Purpose: per-device pinctrl bookkeeping embedded into the device core.
- Important symbols/config: `struct dev_pin_info` containing cached pinctrl handle and standard states; `pinctrl_init_done()` and `dev_pinctrl()`.
- Dependencies/integration: used by the device core to remember pinctrl state associations for each device when `CONFIG_PINCTRL` is enabled.
- Risks/study notes: very small but important layering header; it exposes how standard state caching is attached to `struct device` via `dev->pins`.

## `sources/bpf-next/include/linux/pinctrl/machine.h`
- Purpose: board/machine mapping API for declaring pinctrl state mappings outside DT-driven discovery.
- Important symbols/config: `enum pinctrl_map_type`; `struct pinctrl_map_mux`, `struct pinctrl_map_configs`, `struct pinctrl_map`; many convenience macros like `PIN_MAP_MUX_GROUP_*` and `PIN_MAP_CONFIGS_*`; registration APIs `pinctrl_register_mappings()` and devm variant.
- Dependencies/integration: lets machine code associate device names, controller names, mux groups, and config arrays with named pinctrl states.
- Risks/study notes: mappings are string-keyed (`dev_name`, `ctrl_dev_name`, state names), so refactoring names can silently break lookup. The macros compute `num_configs` with `ARRAY_SIZE`, so they assume true arrays, not pointers.
