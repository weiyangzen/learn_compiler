## `sources/bpf-next/include/linux/pm_domain.h`
Defines the generic power-domain (genpd) kernel interface: attachment flags (`PD_FLAG_*`), provider flags (`GENPD_FLAG_*`), core objects (`generic_pm_domain`, `generic_pm_domain_data`, `gpd_link`), and attach/detach/performance-state APIs. It depends on the device model, runtime PM, DT/OF, OPP, notifier, locking, and CPU mask types; the `CONFIG_PM_GENERIC_DOMAINS*`, `CONFIG_PM`, and `CONFIG_PM_GENERIC_DOMAINS_OF` guards provide either real APIs or ENOSYS/EOPNOTSUPP stubs. Integration-wise this is the contract between PM-domain providers, consumers, OF plumbing, and runtime PM/OPP performance-state handling; study `generic_pm_domain` field semantics carefully because backend callbacks, state accounting, notifier ordering, and lock flavor (`mutex`/`spinlock`/`raw_spinlock`) are central correctness risks.

## `sources/bpf-next/include/linux/pm_opp.h`
Declares the Operating Performance Point framework API: OPP descriptors (`dev_pm_opp_supply`, `dev_pm_opp_data`, `dev_pm_opp_key`), per-device config (`dev_pm_opp_config`), lookup/change helpers, notifier hooks, DT loaders, cpufreq integration, and scoped cleanup helpers (`DEFINE_FREE`). Dependencies include device/clock/regulator, energy model, notifier, cpumask, OF, and cpufreq; `CONFIG_PM_OPP`, `CONFIG_OF`, and `CONFIG_CPU_FREQ` gate most behavior. Integration role is to let drivers describe, query, and switch voltage/frequency/performance states in concert with regulators, clocks, genpd, and energy-model registration; main risks are lifetime/refcount mistakes on `dev_pm_opp`/`opp_table`, mismatched required-OPP topology, and assuming stubbed-out success on !`CONFIG_PM_OPP`.

## `sources/bpf-next/include/linux/pm_qos.h`
Provides PM QoS and frequency QoS data structures and APIs for latency/frequency constraints at CPU and device scope. Important objects are `pm_qos_constraints`, `dev_pm_qos`, `freq_constraints`, and request wrappers (`pm_qos_request`, `dev_pm_qos_request`, `freq_qos_request`); values are intentionally 32-bit for lockless atomic reads, and `CONFIG_PM`, `CONFIG_CPU_IDLE`, and `CONFIG_PM_QOS_CPU_SYSTEM_WAKEUP` select real implementations versus trivial defaults. This integrates power management with scheduler/idle paths and device policy by aggregating min/max constraints and flags; risks are misreading default/no-constraint semantics, using the wrong request type, or assuming inline stubs imply meaningful QoS enforcement when PM is disabled.

## `sources/bpf-next/include/linux/pm_runtime.h`
Exposes the runtime PM API surface, including workqueue entry points, state predicates, autosuspend helpers, usage-counter operations, guard macros, and the `DEFINE_RUNTIME_DEV_PM_OPS` family for dev_pm_ops wiring. It depends on `struct device` power fields, PM core internals, `CONFIG_PM`, and `CONFIG_PM_SLEEP`; many helpers are thin wrappers around `__pm_runtime_idle/suspend/resume` with explicit flag composition (`RPM_*`). Integration role is large: drivers use this header to coordinate probe/remove, autosuspend, device links, supplier handling, and system-sleep bridging; study notes are that return codes are subtle, `pm_runtime_get_sync()` keeps the usage count incremented on failure, and the RAII/ACQUIRE macros only help if callers still check `PM_RUNTIME_ACQUIRE_ERR()`.

## `sources/bpf-next/include/linux/pm_wakeirq.h`
Very small helper interface for binding a dedicated wake IRQ to a device (`dev_pm_set_wake_irq*`, `dev_pm_clear_wake_irq`, managed variant). It is entirely `CONFIG_PM`-gated, with no-op stubs otherwise. Integration-wise this is a narrow contract between PM-capable drivers and wakeup infrastructure; the main study point is that callers must not rely on these stubs to prove wake capability on non-PM builds.

## `sources/bpf-next/include/linux/pm_wakeup.h`
Defines wakeup-source accounting and device wakeup capability helpers. Key pieces are `struct wakeup_source`, `device_can/may_wakeup()`, wakeup-path markers, wakeup source registration, stay-awake/relax/event APIs, and `device_init_wakeup()`/`devm_device_init_wakeup()`. It depends on `struct device` power fields and `CONFIG_PM_SLEEP`; integration is with system suspend, sysfs-visible wakeup stats, wake IRQs, and autosleep inhibition. Risks center on configuration-dependent semantics (`should_wakeup` vs `wakeup` object), the header’s requirement to be included via `device.h`, and correctly pairing wakeup source activation/deactivation to avoid false suspend blockers.

## `sources/bpf-next/include/linux/pmbus.h`
Contains PMBus core driver flags and platform data. The flags (`PMBUS_SKIP_STATUS_CHECK`, `PMBUS_NO_CAPABILITY`, `PMBUS_USE_COEFFICIENTS_CMD`, etc.) encode chip-specific probing/protection quirks; `pmbus_platform_data` adds board flags plus regulator init data. Integration role is provider-to-core configuration for PMBus hwmon/regulator drivers; study notes are that these flags materially change detection/error-recovery behavior, so a wrong setting can make unsupported registers appear valid or hide write-protection state.

## `sources/bpf-next/include/linux/pmu.h`
Legacy PowerMac PMU interface for battery, RTC, shutdown/restart, backlight, and ADB request handling. Important symbols are request helpers (`pmu_request`, `pmu_queue_request`, `pmu_wait_complete`), PM hooks (`pmu_suspend/resume`), battery globals (`pmu_batteries`, `pmu_power_flags`), and battery/model flag constants. It integrates architecture/platform code with a specific microcontroller; risks are global-state coupling, compile-time feature branching (`CONFIG_ADB_PMU`, `CONFIG_SUSPEND`, `CONFIG_PPC32`), and the age/platform specificity of the ABI.

## `sources/bpf-next/include/linux/pnp.h`
Defines Linux Plug and Play core data structures, resource accessors, protocol/driver/card/device types, and registration/resource-management APIs. Key objects are `pnp_dev`, `pnp_card`, `pnp_protocol`, `pnp_driver`, `pnp_card_driver`; inline helpers expose I/O, MEM, IRQ, DMA resources and capability predicates. It depends on the driver model, resources, console suspend policy, and optional protocols (`ISAPNP`, `PNPBIOS`, `PNPACPI`); integration is between firmware-enumerated PnP devices, protocol backends, and driver binding. Risks include using capability macros without considering console suspend restrictions, interpreting resource accessors when `CONFIG_PNP` is off, and the multiple linked-list memberships in device/card objects.

## `sources/bpf-next/include/linux/poison.h`
Centralizes poison values used across kernel subsystems to catch use-after-free, uninitialized list entries, redzones, and debug sentinel states. Important definitions include `LIST_POISON*`, `PAGE_POISON`, `POISON_FREE`, `BPF_PTR_POISON`, `VFS_PTR_POISON`, etc., optionally offset by `CONFIG_ILLEGAL_POINTER_VALUE`. Integration role is diagnostic: many allocators and container subsystems use these constants to make bugs fail loudly. Study notes: these are ABI-internal debug contracts only, and some values are consumed with extra embedded bits (`PP_SIGNATURE`), so they are not arbitrary interchangeable sentinels.

## `sources/bpf-next/include/linux/poll.h`
Defines the internal polling/select substrate used by file `->poll` operations and select/poll syscalls. Important symbols are `poll_table`, `poll_wait()`, `poll_requested_events()`, `vfs_poll()`, `poll_wqueues`, stack-allocation sizing macros, and protocol conversion helpers `mangle_poll()`/`demangle_poll()`. It integrates filesystem file operations, wait queues, and syscall frontend code; risks are forgetting `poll_wait()` ordering guarantees, assuming `file->f_op->poll` always exists, and mishandling EPOLL/POLL bit translations.

## `sources/bpf-next/include/linux/polynomial.h`
Minimal API for evaluating an integer polynomial described as term metadata (`polynomial_term`) plus a flexible-array `polynomial` container. The key exported symbol is `polynomial_calc()`. Integration is small but likely used by platform/thermal/power calibration code; the study point is that terms carry pre-distributed divider information, so correctness depends on how producer code normalizes coefficients/dividers before evaluation.

## `sources/bpf-next/include/linux/posix-clock.h`
Defines the dynamic POSIX clock device model: operation table (`posix_clock_operations`), persistent clock object (`posix_clock`), per-open context (`posix_clock_context`), and register/unregister entry points. Dependencies include cdev, fs, poll, POSIX timers, and rwsem; drivers embed `struct posix_clock` and supply optional char-device methods alongside clock/time methods. Integration role is bridging clock/timer syscalls and optional file operations to driver-owned hardware clocks; risks are lifetime/zombie handling and making sure `dev->release` covers embedded private storage.

## `sources/bpf-next/include/linux/posix-timers.h`
Declares POSIX timer and CPU-timer internals, including clockid encoding helpers, CPU timer queue wrappers, `struct k_itimer`, and lifecycle/signal-delivery helpers. It depends on alarmtimer, pid/signal/task internals, hrtimer/timerqueue, rcuref, and `CONFIG_POSIX_TIMERS*`; the `k_itimer` layout separates read-mostly and hot fields and embeds different timer backends in a union. Integration-wise this is core kernel timer infrastructure connecting syscalls, signal queues, per-task/per-process CPU timers, and alarm timers; study risks are clockid encoding assumptions, refcounting via `rcuref`, and the many config-dependent no-op/stub paths.

## `sources/bpf-next/include/linux/posix-timers_types.h`
Provides shared type definitions for POSIX CPU timer state and clockid bit layout. Key items are the `CPUCLOCK_*` macros, `CLOCKFD` encoding, and `struct posix_cputimers` / `posix_cputimers_work` under `CONFIG_POSIX_TIMERS`. Integration role is to let task and signal structures embed consistent per-clock timer bases; the main study point is understanding the packed clockid bit scheme because higher layers derive pid/fd/thread-vs-process semantics directly from it.

## `sources/bpf-next/include/linux/posix_acl.h`
Defines in-kernel POSIX ACL objects (`posix_acl`, `posix_acl_entry`), refcounted lifetime helpers, iteration macro, cache helpers, and VFS/filesystem ACL APIs. Dependencies include slab, RCU, refcounting, inode/dentry/idmap types, and `CONFIG_FS_POSIX_ACL`; the flexible-array object is intentionally structured with `struct_group_tagged` and a static layout assertion. Integration role is filesystem permission mediation, inode ACL caching, xattr-backed ACL persistence, and mode/ACL transformations; risks are refcount/RCU misuse and relying on stubbed success paths when ACL support is compiled out.

## `sources/bpf-next/include/linux/posix_acl_xattr.h`
Maps between in-kernel ACLs and xattr wire format. Key helpers are `posix_acl_xattr_size()`, `posix_acl_xattr_count()`, `posix_acl_from_xattr()`, `posix_acl_to_xattr()`, `posix_acl_xattr_name()`, and `posix_acl_type()`. Integration is between filesystem xattr handlers and ACL core; study notes are that size/count validation is strict, the access/default ACL names are hard-coded ABI strings, and `posix_acl_from_xattr()` is unavailable without `CONFIG_FS_POSIX_ACL`.

## `sources/bpf-next/include/linux/power/bq2415x_charger.h`
Platform-data header for TI bq2415x chargers. It defines charger modes (`bq2415x_mode`) and `bq2415x_platform_data` fields for current/voltage defaults, sense resistor, and an optional notification power-supply name. Integration role is old-style board data into the charger driver; main risk is that several fields use sentinel `-1` or invalid resistor values to disable configuration paths, so consumers must distinguish “unspecified” from real electrical values.

## `sources/bpf-next/include/linux/power/bq24190_charger.h`
Tiny platform-data header for TI bq24190, only carrying optional `regulator_init_data`. It depends on regulator machine data. Integration is straightforward charger-regulator registration; study note is that this is board-data-era configuration, not a rich runtime ABI.

## `sources/bpf-next/include/linux/power/bq24735-charger.h`
Defines `struct bq24735_platform` with charge/input current/voltage, exported supply name, external-control flag, and `supplied_to` metadata. It depends on power-supply types. Integration role is platform provisioning for the bq24735 charger driver; risk is mostly conventional C ABI fragility around raw pointers and count fields (`supplied_to`/`num_supplicants`).

## `sources/bpf-next/include/linux/power/bq25890_charger.h`
Another small platform-data header carrying only optional regulator init data for TI bq25890. It forward-declares `struct regulator_init_data`. Integration is charger/regulator setup; there is little logic here beyond the expectation that board code owns the pointed data lifetime.

## `sources/bpf-next/include/linux/power/bq27xxx_battery.h`
Declares chip IDs for many TI fuel-gauge variants, bus access callbacks, cache/layout structures, the main `bq27xxx_device_info`, and setup/update/teardown entry points plus PM ops export. Dependencies include power_supply, delayed work, mutexes, and device model. Integration role is the common internal contract for bq27xxx transport drivers and the battery power-supply implementation; risks are variant-specific behavior hidden behind a large chip enum, transport callback correctness, and cache synchronization around `removed`/`last_update`/workqueue state.

## `sources/bpf-next/include/linux/power/charger-manager.h`
Defines the charger-manager framework’s cable/regulator/manager descriptors used to coordinate multiple chargers, extcon state, battery polling, thermal limits, and an aggregate power-supply view. Key objects are `charger_cable`, `charger_regulator`, `charger_desc`, and `charger_manager`; dependencies include power_supply, extcon, alarmtimer, and optional thermal support. Integration-wise it is a policy layer above individual charger/fuel-gauge drivers; study risks are cross-object pointer wiring, suspend/charging duration policy fields, and extcon-notifier-driven enable/disable behavior.

## `sources/bpf-next/include/linux/power/gpio-charger.h`
Simple platform-data definition for a GPIO-backed charger power-supply. `gpio_charger_platform_data` provides name, `power_supply_type`, and supply relationships. Integration is with a charger driver that exports a fixed charger type/state from GPIO; risk surface is mostly stale board-data naming and raw pointer/count consistency.

## `sources/bpf-next/include/linux/power/jz4740-battery.h`
Minimal platform-data header for the JZ4740 battery driver: `power_supply_info` plus a charger-state GPIO and polarity flag. Integration role is battery-description plus GPIO hookup for a board file; study note is that it relies on `power_supply_info` semantics for nominal battery properties rather than richer battery-info tables.

## `sources/bpf-next/include/linux/power/max17042_battery.h`
Large Maxim fuel-gauge internal header defining register maps for multiple related chips, chip-type enums, initialization/config payload structs, defaults, and platform data. Important symbols are the register enums (`max17042_register`, `max17055_register`, etc.), `max17042_config_data`, and `max17042_platform_data`; many fields map directly to device register addresses and battery characterization tables. Integration role is bridging board-specific characterization data and runtime register programming in the Maxim battery driver family; main risks are packed hardware configuration ABI, chip-family divergence in shared enums, and the electrical-unit expectations on fields like `r_sns`, voltage, and temperature.

## `sources/bpf-next/include/linux/power/max77705_charger.h`
Internal register/bitfield description for the Maxim MAX77705 charger, plus predeclared `reg_field` mappings and a driver data struct. Important content is the large set of `MAX77705_*` bit definitions, `enum max77705_field_idx`, `max77705_reg_field[]`, and `struct max77705_charger_data`. It depends on regmap/regmap-field and power-supply battery info; integration is direct with a regmap-based charger driver. Risks are high because the static `reg_field` table is effectively hardware ABI, and mistaken shifts/masks or current-step assumptions would misprogram charging limits or modes.

## `sources/bpf-next/include/linux/power/power_on_reason.h`
Pure string constant header enumerating normalized textual power-on reasons (`REGULAR`, `RTC`, `WATCHDOG`, etc.). Integration role is lightweight shared vocabulary for reporting reset/wakeup causes. Study note: these are presentation strings, not enums, so consistency relies on exact string reuse.

## `sources/bpf-next/include/linux/power/sbs-battery.h`
Tiny platform-data struct for SBS gas-gauge drivers containing I2C retry counters. Integration is with an SBS battery implementation that needs policy for transient bus/readback failures. Risk is low, but values directly shape retry behavior after external-change notifications.

## `sources/bpf-next/include/linux/power/smartreflex.h`
OMAP SmartReflex header describing hardware register offsets/bitfields, platform/class abstractions, n-value tables, and enable/configure APIs. Key objects are `omap_sr`, `omap_sr_class_data`, `omap_sr_nvalue_table`, and `omap_sr_data`; dependencies include platform devices, clock/delay helpers, and OMAP voltage-domain data. Integration role is voltage adaptive scaling support tied to OMAP PMIC/voltage-domain logic; risks are hardware-specific bitfield programming, class-driver coordination, and timeout/polling behavior (`sr_test_cond_timeout`) in latency-sensitive power control.

## `sources/bpf-next/include/linux/power/twl4030_madc_battery.h`
Platform-data header for a TWL4030 MADC-based “dumb” battery driver. It defines per-voltage calibration points (`twl4030_madc_bat_calibration`) and `twl4030_madc_bat_platform_data` with total capacity plus separate charging/discharging curves. Integration role is board-provided voltage-to-capacity heuristics; risk is that capacity estimation quality depends entirely on these tables, including explicit end markers and size fields.

## `sources/bpf-next/include/linux/power_supply.h`
Core power-supply subsystem interface and data model. It defines status/type/property enums, `power_supply_desc`, `power_supply`, registration/query APIs, notifier hooks, supplier/supplicant relationships, extension mechanism, and the rich `power_supply_battery_info` structure for charger and capacity modeling. Dependencies span device model, workqueues, LEDs, thermal, sysfs, and notifier infrastructure; integration is broad across chargers, batteries, USB/PD power sources, thermal zones, and userspace sysfs/uevent ABI. Study risks are enum/property unit conventions, config-dependent APIs, the distinction between class callbacks and helper wrappers, and the large static battery-info schema whose fields encode charging and capacity algorithms rather than just metadata.

## `sources/bpf-next/include/linux/powercap.h`
Defines the powercap sysfs framework: control types, zones, constraints, and their callback contracts. Important structs are `powercap_control_type`, `powercap_zone`, `powercap_zone_constraint`, plus their ops tables and register/unregister APIs; the framework builds hierarchical devices with optional power/energy monitoring and limit windows. Integration role is a generic policy/telemetry layer for technologies like RAPL; risks are ownership/lifetime semantics (`allocated`, `release` callbacks), parent/child unregister ordering, and mandatory-vs-optional constraint callbacks.

## `sources/bpf-next/include/linux/ppp-comp.h`
PPP compression plugin interface. `struct compressor` defines transmit and receive side alloc/init/reset/compress/decompress/stat hooks, module ownership, and extra-SKB requirements; the header also sets compile-time inclusion toggles for compression methods and defines decompressor error codes. Integration role is between PPP core and compression algorithm modules via `ppp_register_compressor()`. Risks include asymmetric state handling across compress/decompress paths and the semantic difference between `DECOMP_ERROR` and `DECOMP_FATALERROR`, which exists for protocol/patent-driven behavior.

## `sources/bpf-next/include/linux/ppp_channel.h`
Defines the interface between generic PPP core and a transport channel. Key types are `ppp_channel_ops` and `ppp_channel`, plus kernel-side registration, input/output, and path-filling helpers. Dependencies include skbuff, poll, and network namespaces; integration is with serial, tunnel, or other media-specific PPP transports. Study notes: channel implementations must manage lifetime so no callbacks race with `ppp_unregister_channel()`, and the `direct_xmit`/`hdrlen`/`mtu` fields are part of the transport contract, not just metadata.

## `sources/bpf-next/include/linux/ppp_defs.h`
Small PPP utility header extending UAPI definitions with FCS calculation and protocol-field helpers. Important symbols are `PPP_FCS()`, `ppp_proto_is_valid()`, and `ppp_skb_is_compressed_proto()`. Integration role is validation/parsing in PPP data paths; the main study point is the RFC-derived protocol validity rule and the assumption that the caller presents an uncompressed or skb-backed protocol field correctly aligned at `skb->data`.

## `sources/bpf-next/include/linux/pps_gen_kernel.h`
Kernel API for PPS generator devices rather than PPS timestamp sources. It defines `pps_gen_source_info`, `pps_gen_device`, max source count, sysfs group export, and register/unregister/event APIs. Dependencies include the PPS generator UAPI, cdev, and device model; integration is as a char-device-facing generator subsystem with optional system-clock backing. Risks are similar to other char-device subsystems: ownership via `info->owner`, event sequencing, and keeping enable/state transitions coherent.

## `sources/bpf-next/include/linux/pps_kernel.h`
Core kernel PPS source API. Important pieces are `pps_source_info`, `pps_event_time`, `pps_device`, cdev registration helpers, source register/unregister/event entry points, and timestamp conversion helpers (`pps_get_ts`, `pps_sub_ts`). It integrates hardware timestamp sources with char devices, PPS params, async notification, and optional raw-clock capture under `CONFIG_NTP_PPS`. Risks are event sequencing/current-mode handling and maintaining correct real/raw timestamp pairing when applying delays or echo callbacks.

## `sources/bpf-next/include/linux/pr.h`
Defines block-layer persistent reservation support contracts. Key data structures are `pr_keys`, `pr_held_reservation`, and `pr_ops`, covering register/reserve/release/preempt/clear and readback operations. Integration role is between generic block code and device-specific reservation implementations; study notes are that `pr_read_keys()` uses a retry-by-size protocol and that the API is storage-semantic, not just bookkeeping.

## `sources/bpf-next/include/linux/prandom.h`
Fast pseudorandom state definition and helpers. `struct rnd_state` holds four 32-bit state words; exported routines generate words/bytes or seed per-CPU state, and `prandom_seed_state()` derives minimally valid seeds using `__seed()`. Integration role is lightweight non-cryptographic randomness for kernel internals, layered on `random.h` for full-state seeding. Risk is conceptual: this is explicitly pseudo-random and unsuitable for security-sensitive use.

## `sources/bpf-next/include/linux/preempt.h`
Central header for preemption-count layout, execution-context predicates, preempt enable/disable primitives, guards, preempt notifiers, and preemption-model queries. Important content includes the bit allocations for preempt/softirq/hardirq/NMI state, `in_*()` macros, `preempt_disable()/enable()`, nested-preemption helpers for PREEMPT_RT, notifier interfaces, and model detection (`preempt_model_*`). It integrates deeply with scheduler, interrupt, lockdep, and RT behavior; the biggest study risks are config-dependent semantics (`CONFIG_PREEMPT_COUNT`, `CONFIG_PREEMPTION`, `CONFIG_PREEMPT_RT`, `CONFIG_PREEMPT_DYNAMIC`) and using context-detection macros like `in_atomic()` too casually outside their documented limits.
