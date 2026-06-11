## `sources/bpf-next/drivers/gpio/gpiolib-acpi-core.c`
Purpose: main ACPI-to-gpiolib bridge for GPIO discovery, ACPI event IRQ hookup, OpRegion handling, and driver GPIO mapping. It translates ACPI `GpioIo`/`GpioInt` resources and `_DSD` references into `gpio_desc`/IRQ usage.

Important symbols/configuration:
- `struct acpi_gpio_chip`, `acpi_gpiochip_add/remove()`: per-chip ACPI state attached via `acpi_attach_data()`.
- `struct acpi_gpio_event`, `acpi_gpiochip_request_interrupts()/free_interrupts()`: discovers `_AEI` resources, binds `_Exx/_Lxx` or `_EVT` handlers, requests IRQs, optionally wake-enables them.
- `acpi_find_gpio()`, `acpi_dev_gpio_irq_wake_get_by()`, `acpi_gpio_count()`: public lookup/count APIs used by generic GPIO consumer paths.
- `acpi_gpio_adr_space_handler()`: ACPI GPIO OpRegion backend, caching requested descriptors in `conns`.
- Driver mapping support: `acpi_dev_add_driver_gpios()`, `devm_acpi_dev_add_driver_gpios()`.

Dependencies/integration:
- Heavy ACPICA integration: `acpi_walk_resources`, `_CRS`, `_DSD`, OpRegion address-space handlers, ACPI wake flags.
- Uses gpiolib descriptor APIs, IRQ APIs, pin debounce config, firmware-node helpers.
- Depends on quirks/deferred IRQ logic from `gpiolib-acpi-quirks.c` and declarations in `gpiolib-acpi.h`.

Risks:
- Descriptor lifetime has explicit FIXME comments in `acpi_get_gpiod()`; returned desc outlives temporary `gpio_device` ref.
- Event setup ignores many failures by returning `AE_OK`, so firmware issues degrade silently except for logs.
- Flag override behavior is subtle: firmware IoRestriction may override caller flags unless `ACPI_GPIO_QUIRK_NO_IO_RESTRICTION`.
- OpRegion shared/event borrowing logic is complex and concurrency-sensitive around `conns`/`events`.

Study notes:
- Trace lookup flow: `_DSD` property lookup -> `fwnode_reference_args` -> `_CRS` resource lookup -> `gpio_desc`.
- `_CRS` fallback is intentionally disabled when ACPI properties or driver mappings exist.
- Debounce values are ACPI hundredths of milliseconds, converted to microseconds by `* 10`.

## `sources/bpf-next/drivers/gpio/gpiolib-acpi-quirks.c`
Purpose: centralizes ACPI GPIO quirk policy, module parameters, and deferred `_AEI` IRQ registration timing.

Important symbols/configuration:
- Module params: `run_edge_events_on_boot`, `ignore_wake`, `ignore_interrupt`.
- Deferred IRQ list: `acpi_gpio_add_to_deferred_list()`, `acpi_gpio_remove_from_deferred_list()`, `acpi_gpio_handle_deferred_request_irqs()`.
- Quirk matching: `gpiolib_acpi_quirks[]` DMI table feeding `acpi_gpio_setup_params()`.

Dependencies/integration:
- Consumed by `gpiolib-acpi-core.c` for boot-edge triggering and per-controller/pin ignore decisions.
- Uses DMI matching and initcall ordering (`postcore_initcall`, `late_initcall_sync`) to apply system-specific behavior before/after GPIO chip init.

Risks:
- Ignore lists are string-parsed at runtime with `simple_strtoul`; malformed values only log once and then silently disable intended filtering.
- Deferred IRQ registration changes ordering semantics for built-in drivers; bugs here affect event-vs-OpRegion races at boot.
- DMI quirks are static/manual and can easily lag new broken firmware variants.

Study notes:
- The DMI table documents real firmware pathologies: spurious wakeups, bogus event handlers, floating pins.
- `run_edge_events_on_boot = -1` means “auto”, resolved by DMI quirk presence.

## `sources/bpf-next/drivers/gpio/gpiolib-acpi.h`
Purpose: public internal header for ACPI GPIO helper entry points and quirk hooks.

Important symbols/configuration:
- Core APIs: `acpi_gpiochip_add/remove`, `acpi_gpiochip_request_interrupts/free_interrupts`, `acpi_find_gpio`, `acpi_gpio_count`.
- Deferred IRQ helpers and ignore-list API.
- `CONFIG_ACPI` stubs return inert defaults (`-ENOENT`, `-ENODEV`, no-op).

Dependencies/integration:
- Included by GPIO core/ACPI helper sources.
- Encodes build-time behavior split for non-ACPI kernels.

Risks:
- Some declarations expose list-based helpers (`acpi_gpio_process_deferred_list`) without including list types locally; callers rely on transitive includes.

Study notes:
- Good map of what the rest of gpiolib expects from the ACPI layer.

## `sources/bpf-next/drivers/gpio/gpiolib-cdev.c`
Purpose: implements the GPIO character-device userspace ABI: chip info, line info, line requests, line value I/O, edge events, reconfiguration, watch notifications, and v1 compatibility.

Important symbols/configuration:
- Static assertions validate UAPI struct alignment and packing for compat safety.
- V1 ABI (`CONFIG_GPIO_CDEV_V1`): `linehandle_*`, `lineevent_*`.
- V2 ABI: `struct linereq`, `struct line`, `linereq_create()`, `linereq_get_values()`, `linereq_set_values()`, `linereq_set_config()`.
- Edge/event machinery: `edge_irq_handler/thread`, `debounce_setup`, `edge_detector_setup/update/stop`, optional HTE path.
- Chip-wide chardev state: `struct gpio_chardev_data`, lineinfo watch/read/poll, notifier callbacks.
- Registration entry points: `gpiolib_cdev_register()`, `gpiolib_cdev_unregister()`.

Dependencies/integration:
- Deeply tied to `struct gpio_desc`, `gpio_device`, gpiolib notifiers, pinctrl availability checks, anon inode/file descriptor helpers, and IRQ/HTE subsystems.
- Exposes UAPI from `<uapi/linux/gpio.h>`; ABI stability matters.
- `gpiod_line_state_notify()` feeds lineinfo watch events.

Risks:
- Large concurrency surface: SRCU for chip lifetime, mutexes for config, spinlocks for FIFOs, notifier/workqueue interactions, hardirq/threaded IRQ handoff.
- Event sequencing differs across single-line vs multi-line requests and HTE vs non-HTE; regressions here are ABI-visible.
- Software debounce and HTE coexistence is subtle, especially sequence-number compensation and discarded-event accounting.
- Multiple cleanup paths rely on `DEFINE_FREE`, notifier unregister order, and `free_irq_label(free_irq(...))` conventions.

Study notes:
- Read by subsystem slice: v2 request lifecycle, event path, lineinfo watch path, then v1 compat.
- The code treats “used” as advisory; actual exclusivity still depends on request success.
- V2 configuration validation is where most ABI policy lives: direction, bias, drive, debounce, edge/event-clock constraints.

## `sources/bpf-next/drivers/gpio/gpiolib-cdev.h`
Purpose: internal header exposing GPIO chardev registration hooks.

Important symbols/configuration:
- `gpiolib_cdev_register(struct gpio_chip *gc, dev_t devt)`
- `gpiolib_cdev_unregister(struct gpio_device *gdev)`

Dependencies/integration:
- Called from broader gpiolib chip/device registration code.
- Keeps chardev implementation isolated from the rest of the subsystem.

Risks:
- Very small surface, but signature split (`gpio_chip` in register, `gpio_device` in unregister) requires callers to track which object phase they are in.

Study notes:
- Useful only as an entry-point map into `gpiolib-cdev.c`.

## `sources/bpf-next/drivers/gpio/gpiolib-devres.c`
Purpose: resource-managed wrappers around descriptor and gpiochip acquisition/release.

Important symbols/configuration:
- Managed descriptor getters: `devm_gpiod_get*`, `devm_fwnode_gpiod_get_index()`, `devm_gpiod_get_array*`.
- Managed release helpers: `devm_gpiod_put`, `devm_gpiod_put_array`.
- Deprecated escape hatch: `devm_gpiod_unhinge()`.
- Managed chip registration: `devm_gpiochip_add_data_with_key()`.

Dependencies/integration:
- Relies on device devres action API (`devm_add_action_or_reset`, `devm_release_action`, `devm_remove_action_nowarn`).
- Wraps core gpiod/gpiochip functions rather than implementing GPIO logic itself.

Risks:
- Nonexclusive descriptors intentionally suppress duplicate devres actions via `devm_is_action_added()`, so lifetime reasoning differs from exclusive paths.
- `devm_gpiod_unhinge()` is explicitly deprecated and hints at unresolved ownership design issues.

Study notes:
- This file is mostly lifecycle glue; behavior follows underlying `gpiod_*` semantics exactly.

## `sources/bpf-next/drivers/gpio/gpiolib-legacy.c`
Purpose: compatibility layer for deprecated integer GPIO APIs.

Important symbols/configuration:
- `gpio_request()`, `gpio_free()`, `gpio_request_one()`.
- Managed legacy wrapper: `devm_gpio_request_one()`.

Dependencies/integration:
- Converts legacy integer GPIO numbers to descriptors with `gpio_to_desc()`.
- Uses descriptor request/direction APIs under the hood.

Risks:
- `gpio_request()` returns `-EPROBE_DEFER` when `gpio_to_desc()` is absent, preserving historical “may appear later” semantics.
- These APIs are deprecated; they preserve old behavior rather than enforcing newer descriptor conventions.

Study notes:
- Small file, mainly valuable for understanding legacy consumers and probe-deferral compatibility.

## `sources/bpf-next/drivers/gpio/gpiolib-of.c`
Purpose: Open Firmware / Device Tree GPIO lookup, flag translation, compatibility quirks, gpio-hog dynamic handling, and pin range registration.

Important symbols/configuration:
- Lookup/count: `of_find_gpio()`, `of_gpio_count()`, `of_get_named_gpiod_flags()`.
- Flag mapping: private `enum of_gpio_flags`, `of_convert_gpio_flags()`.
- Quirk layers: `of_gpio_flags_quirks()`, `of_find_gpio_rename()`, `of_find_mt2701_gpio()`, `of_find_trigger_gpio()`.
- Chip helpers: `of_gpiochip_add/remove()`, `of_gpiochip_get_lflags()`, `of_gpiochip_instance_match()`.
- Translation defaults: `of_gpio_twocell_xlate()`, `of_gpio_threecell_xlate()`.
- Optional dynamic hog notifier: `gpio_of_notifier`.

Dependencies/integration:
- Uses OF phandle parsing, pinctrl range APIs, regulator/SPI/MMC/etc. compatibility-specific quirks guarded by Kconfig.
- Bridges DT lookup results into gpiolib descriptor and lookup-flag semantics.
- Works with chip-provided `of_xlate` and optional `of_node_instance_match`.

Risks:
- Large quirk surface for legacy bindings and wrong historical polarity definitions; behavior depends on many unrelated Kconfig symbols.
- Shared assumptions about 2-cell/3-cell bindings can silently skip unusual controllers.
- Pin range parsing/trimming is easy to misread; off-by-one or bad DT data impacts mux integration.

Study notes:
- Separate “normal property lookup” from “quirk fallback” mentally.
- `of_gpio_flags_quirks()` is where Linux intentionally overrides DT-specified semantics for compatibility.
- `of_gpiochip_add()` also marks gpio-hog child nodes populated.

## `sources/bpf-next/drivers/gpio/gpiolib-of.h`
Purpose: internal header for OF/DT GPIO helpers with `CONFIG_OF_GPIO` stubs.

Important symbols/configuration:
- Public helper set: `of_find_gpio`, `of_gpiochip_add/remove`, `of_gpio_count`, `of_gpiochip_get_lflags`, `of_gpiochip_instance_match`.
- `gpio_of_notifier` exported when OF dynamic support is enabled in implementation.

Dependencies/integration:
- Used by gpiolib core during chip registration and GPIO consumer lookup.
- Build stubs fall back to `-ENOENT`/`0`/`false` depending on API.

Risks:
- Stub behavior differs by function; callers must know whether `0`, `false`, or `-ENOENT` is the “feature absent” signal.

Study notes:
- Good summary of DT-facing internal services.

## `sources/bpf-next/drivers/gpio/gpiolib-shared.c`
Purpose: implements shared-GPIO infrastructure by scanning firmware for multiply-referenced GPIOs, creating auxiliary proxy devices/lookups, and providing shared-descriptor acquisition.

Important symbols/configuration:
- Discovery state: `struct gpio_shared_entry` (one pin), `struct gpio_shared_ref` (one consumer reference), global `gpio_shared_list`.
- OF scan path: `gpio_shared_of_scan()` / `gpio_shared_of_traverse()`.
- Proxy infrastructure: `gpio_shared_make_adev()`, `gpio_shared_add_proxy_lookup()`, special reset-gpio handling via `gpio_shared_setup_reset_proxy()` and `gpio_shared_dev_is_reset_gpio()`.
- Chip integration: `gpiochip_setup_shared()`, `gpio_device_teardown_shared()`.
- Shared descriptor lifecycle: `gpiod_shared_desc_create()`, `devm_gpiod_shared_get()`, `gpio_shared_release()`.

Dependencies/integration:
- Depends on OF scanning, auxiliary bus, lookup tables (`gpiod_lookup_table`), firmware nodes, and core descriptor request/commit paths.
- Header/API suggests broader subsystem support, but this implementation currently only scans OF.
- Uses `postcore_initcall(gpio_shared_init)` to precompute shared pins before chip setup.

Risks:
- New/complex subsystem with global mutable state, custom proxy devices, and cross-device lookup injection.
- OF scan intentionally ignores many nonstandard GPIO naming quirks; shared-GPIO support may miss legacy bindings.
- `entry->index = count` looks suspicious: stored “index in property value array” is assigned total count, not loop index `i`; if used later this may be wrong, though it is not consumed in visible code.
- Shared pin reservation happens by force-requesting the descriptor as `"shared"`, which may interact subtly with normal ownership paths.

Study notes:
- Conceptual model: detect duplicated firmware references, hide the real line behind proxy devices, then let consumers acquire a coordinated `gpio_shared_desc`.
- Reset-gpio support is a special-case compatibility path for dynamically created auxiliary reset devices.

## `sources/bpf-next/drivers/gpio/gpiolib-shared.h`
Purpose: declarations and lightweight locking utilities for shared-GPIO support.

Important symbols/configuration:
- Feature-gated APIs: `gpiochip_setup_shared`, `gpio_device_teardown_shared`, `gpio_shared_add_proxy_lookup`.
- `struct gpio_shared_desc`: wraps underlying `gpio_desc`, sleepability, usage/config counters, and either mutex or spinlock.
- `devm_gpiod_shared_get()`.
- `DEFINE_LOCK_GUARD_1(gpio_shared_desc_lock, ...)` plus `gpio_shared_lockdep_assert()`.

Dependencies/integration:
- Consumers of shared GPIOs are expected to use `gpio_shared_desc` locking rather than raw descriptor access.

Risks:
- Header exposes counters/config fields (`cfg`, `usecnt`, `highcnt`) whose update semantics are not visible in this subset; usage discipline likely lives elsewhere.
- Locking is dual-mode (mutex vs spinlock), so callers must use provided guard/assert helpers consistently.

Study notes:
- This header defines the contract: shared descriptors are stateful objects, not plain borrowed `gpio_desc`s.

## `sources/bpf-next/drivers/gpio/gpiolib-swnode.c`
Purpose: software-node GPIO lookup/count implementation, including special handling for undefined GPIO placeholders.

Important symbols/configuration:
- `swnode_find_gpio()`: resolves software-node GPIO references into `gpio_desc` plus native flags.
- `swnode_gpio_count()`: counts indexed references.
- `swnode_get_gpio_device()`: resolves backing controller by fwnode, with fallback-to-label workaround.
- Optional undefined sentinel: `swnode_gpio_undefined`, registered under `CONFIG_GPIO_SWNODE_UNDEFINED`.

Dependencies/integration:
- Uses generic firmware-node reference args, software-node API, gpiolib descriptor lookup, and property naming iteration.
- Supports generic consumer lookup paths parallel to ACPI/OF.

Risks:
- Contains a documented workaround: matching controller by label when no real fwnode attachment exists. That is explicitly described as API abuse and future cleanup target.
- Like ACPI/OF helpers, descriptor lifetime vs temporary `gpio_device` reference has a FIXME.

Study notes:
- Software-node references are expected to provide 2 args: line number and native GPIO flags.
- `-ENOTCONN` is treated specially as “provider node exists but not registered yet”, converted to `-EPROBE_DEFER`.

## `sources/bpf-next/drivers/gpio/gpiolib-swnode.h`
Purpose: internal header for software-node GPIO lookup/count functions.

Important symbols/configuration:
- `swnode_find_gpio()`
- `swnode_gpio_count()`

Dependencies/integration:
- Small adapter layer used by generic gpiod firmware-node lookup code.

Risks:
- None beyond propagation of the implementation’s deferred-probe and native-flag assumptions.

Study notes:
- Minimal surface; mainly a signpost to the implementation.

## `sources/bpf-next/drivers/gpio/gpiolib-sysfs.c`
Purpose: sysfs GPIO exposure, both modern per-chip export interface and legacy `/sys/class/gpio/gpioN` compatibility when configured.

Important symbols/configuration:
- Export/unexport core: `gpiod_export()`, `gpiod_unexport()`, `gpiod_export_link()`.
- Chip sysfs registration: `gpiochip_sysfs_register()`, `gpiochip_sysfs_unregister()`, class init in `gpiolib_sysfs_init()`.
- Per-line sysfs state: `struct gpiod_data`; per-chip sysfs state: `struct gpiodev_data`.
- Attribute handlers: direction/value always; legacy edge/active_low only with `CONFIG_GPIO_SYSFS_LEGACY`.
- Legacy IRQ-backed poll support: `gpio_sysfs_request_irq()`, `gpio_sysfs_free_irq()`.

Dependencies/integration:
- Uses class/device/sysfs infrastructure, descriptor APIs, IRQ requests, and line-state notifications.
- Registers chip-level sysfs devices named `chip%d`; legacy mode also exposes base-based `gpiochipN` and global class export files.

Risks:
- Legacy sysfs edge support manually locks lines as IRQ and has FIXME comments about redundant irq resource handling.
- Export state spans flags, sysfs objects, optional IRQs, and linked lists under `sysfs_lock`; teardown ordering matters.
- Behavior differs significantly depending on `CONFIG_GPIO_SYSFS_LEGACY`, so user-visible ABI is Kconfig-sensitive.

Study notes:
- The file now supports two sysfs models at once: chip-centric export files and optional old global/class layout.
- `gpio_is_visible()` dynamically hides `direction`/`edge` based on chip capabilities and current line mode.

## `sources/bpf-next/drivers/gpio/gpiolib-sysfs.h`
Purpose: internal header exposing sysfs registration hooks with `CONFIG_GPIO_SYSFS` stubs.

Important symbols/configuration:
- `gpiochip_sysfs_register(struct gpio_chip *gc)`
- `gpiochip_sysfs_unregister(struct gpio_chip *gc)`

Dependencies/integration:
- Called from chip registration/removal paths; implementation choice is entirely build-time.

Risks:
- Stubbed-out no-op behavior means callers cannot infer sysfs availability from return value alone when feature is disabled.

Study notes:
- Pure plumbing header; all interesting behavior is in `gpiolib-sysfs.c`.
