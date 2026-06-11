## `sources/bpf-next/drivers/base/bus.c`

- Purpose: core implementation of Linux driver-model bus management. It owns `/sys/bus`, per-bus sysfs objects, device/driver membership lists, bus registration/unregistration, driver bind/unbind controls, iterator helpers, notifier plumbing, and subsystem-style registrations under `/sys/devices/system` or `/sys/devices/virtual`.
- Important symbols:
  - `bus_to_subsys()` is the central bridge from public `struct bus_type` to internal `struct subsys_private`; almost every exported API starts here and depends on its refcount contract.
  - Sysfs plumbing: `driver_ktype`, `bus_ktype`, `drv_attr_show/store`, `bus_attr_show/store`, `bus_create_file()`, `bus_remove_file()`.
  - Device lifecycle on a bus: `bus_add_device()`, `bus_probe_device()`, `bus_remove_device()`.
  - Driver lifecycle on a bus: `bus_add_driver()`, `bus_remove_driver()`, plus manual sysfs hooks `bind`, `unbind`, `uevent`, `drivers_probe`, `drivers_autoprobe`.
  - Iteration/search APIs: `bus_for_each_dev()`, `bus_find_device()`, `bus_find_device_reverse()`, `bus_for_each_drv()`.
  - Subsystem helpers: `subsys_interface_register/unregister()`, `subsys_system_register()`, `subsys_virtual_register()`.
- Dependencies/configuration: tightly coupled to driver core internals from `base.h`, kobject/kset/sysfs infrastructure, `klist`, device probing helpers (`device_attach`, `driver_attach`, `device_driver_detach`), power/core infrastructure, and notifier chains. No compile-time feature split is visible here beyond normal kernel infrastructure.
- Integration role: this file is the bus-side backbone used by `core.c` during `device_add()`/`device_del()`, by bus implementations that call `bus_register()`, and by drivers/userspace via exported symbols and sysfs files. `container.c` in this group is an example consumer via `subsys_system_register()`.
- Risks:
  - Refcount discipline is subtle and intentionally asymmetric in several paths (`bus_put()`, `bus_remove_device()`, `bus_remove_driver()`, subsystem interface unregister). Misunderstanding the “extra reference retained across add” pattern can cause leaks or UAFs in modifications.
  - Error handling in `bus_add_driver()` is intentionally best-effort for some sysfs/group setup; failures after successful bind/module link creation are logged but not rolled back, so user-visible sysfs state can be partial.
  - Manual bind/unbind paths rely on device name lookup from sysfs input; behavior depends on exact device names and current binding state.
  - `bus_sort_breadthfirst()` deliberately breaks klist abstraction under lock; safe only because it assumes exclusive list mutation protection.
- Study notes: trace registration flow as `bus_register()` -> sysfs/kset creation -> `device_add()` in `core.c` -> `bus_add_device()`/`bus_probe_device()`. Also note the distinction between a bus and a “subsystem” root device created by `subsys_register()`.

## `sources/bpf-next/drivers/base/cacheinfo.c`

- Purpose: generic cache-topology discovery and sysfs export for CPUs. It tracks per-CPU cache leaves, populates sharing relationships, exposes `/sys/devices/system/cpu/cpuX/cache/indexY/*`, and updates cache-derived per-CPU slice sizing as CPUs hotplug.
- Important symbols:
  - Per-CPU state: `ci_cpu_cacheinfo`, `ci_cache_dev`, `ci_index_dev`; helpers like `cache_leaves(cpu)` and `per_cpu_cacheinfo_idx(cpu, idx)`.
  - Validity/sharing tests: `last_level_cache_is_valid()`, `last_level_cache_is_shared()`, `cache_leaves_are_shared()`.
  - Discovery pipeline: `fetch_cache_info()` allocates based on early topology count, `detect_cache_attributes()` finalizes levels/leaves and shared maps.
  - Arch/firmware hooks are weak: `cache_setup_acpi()`, `early_cache_level()`, `init_cache_level()`, `populate_cache_leaves()`, `cache_get_priv_group()`.
  - Device-tree-specific parsing under `CONFIG_OF`: `init_of_cache_level()`, `cache_setup_of_node()`, property readers for size/line size/sets/associativity, and cache ID derivation via `cache_of_set_id()`.
  - Hotplug/sysfs lifecycle: `cacheinfo_cpu_online()`, `cacheinfo_cpu_pre_down()`, `cache_add_dev()`, `cpu_cache_sysfs_init/exit()`, registered by `cpuhp_setup_state()` in `cacheinfo_sysfs_init()`.
- Dependencies/configuration:
  - DT support is gated by `CONFIG_OF`; ACPI is used when DT is absent and `acpi_disabled` is false.
  - Many behaviors are delegated to arch code via weak functions and `use_arch_cache_info()`.
  - Uses CPU hotplug, cpumasks, per-CPU storage, and generic device/sysfs helpers from driver core.
- Integration role: sits between firmware/arch cache description and userspace-visible topology. It also feeds kernel-internal sizing through `per_cpu_data_slice_size` and `setup_pcp_cacheinfo()`.
- Risks:
  - Shared state inference falls back to heuristics when DT/ACPI data is missing (`use_arch_info` path assumes L1 private, higher levels shared), so correctness depends on architecture callbacks in weak hook users.
  - `cache_private_groups` is a static mutable array reused across calls; it assumes a single private group shape is acceptable for all leaves once set.
  - Cache info memory is intentionally “never freed” across hotplug in some paths; lifecycle is optimized for reuse, so changes must preserve those assumptions.
  - Shared-map setup/removal depends on matching level and type before comparing IDs/tokens; partial population can leave sysfs less informative if arch hooks do not fully initialize leaves.
- Study notes: the critical split is “count/allocate first, populate later.” Follow `fetch_cache_info()` and `detect_cache_attributes()` separately. For DT systems, note that `fw_token` often carries node identity when `CACHE_ID` is unavailable.

## `sources/bpf-next/drivers/base/class.c`

- Purpose: implementation of driver-model classes and `/sys/class`. It manages class registration, class attributes, class-device iteration, class interfaces, and legacy compatibility classes.
- Important symbols:
  - `class_to_subsys()` mirrors `bus_to_subsys()` for `struct class` -> `struct subsys_private`.
  - Sysfs support: `class_attr_show/store`, `class_ktype`, `class_create_file_ns()`, `class_remove_file_ns()`.
  - Registration lifecycle: `class_register()`, `class_unregister()`, convenience allocators `class_create()` / `class_destroy()`.
  - Device iteration/search: `class_dev_iter_init/next/exit()`, `class_for_each_device()`, `class_find_device()`.
  - Extension hooks: `class_interface_register/unregister()` notify interface objects about existing and future devices in a class.
  - Compatibility layer: `class_compat_register()`, `class_compat_create_link()`, etc., for transitional sysfs layouts.
- Dependencies/configuration: depends on core driver-model internals in `base.h`, kset/sysfs/klist infrastructure, and optional namespace support through `class->ns_type` / `class->namespace`.
- Integration role: provides the class-side container that `core.c` uses when adding class devices, including class symlinks, class lists, and interface callbacks. The `devlink` pseudo-class in `core.c` is a direct consumer.
- Risks:
  - Namespace configuration must be coherent; `class_register()` rejects one-sided `ns_type`/`namespace` setup.
  - Like bus code, iterator helpers hold internal references via `class_to_subsys()` and iterator exit must be paired correctly.
  - `class_for_each_device()` and `class_find_device()` call `class_to_subsys()` and then `class_dev_iter_init()` which itself calls `class_to_subsys()` again; this is intentional but easy to misread when auditing refcounts.
  - Compatibility classes are explicitly transitional; new code should probably avoid depending on them.
- Study notes: compare this file against `bus.c` to understand the shared `subsys_private` pattern. Class objects are lighter than buses: there is no probe/bind logic here, mostly sysfs organization and device lists.

## `sources/bpf-next/drivers/base/component.c`

- Purpose: generic “aggregate device” framework for composing multiple component devices into one higher-level driver. Typical use case is SoC subsystems spread across several independently-probed blocks.
- Important symbols:
  - Core structs: `component`, `aggregate_device`, `component_match`, `component_match_array`.
  - Matching API: `component_match_add_release()`, `component_match_add_typed()`, internal `__component_match_add()`, and common comparators like `component_compare_of()`, `component_compare_dev()`, `component_compare_dev_name()`.
  - Aggregate lifecycle: `component_master_add_with_match()`, `component_master_del()`, `component_master_is_bound()`.
  - Component lifecycle: `component_add()`, `component_add_typed()`, `component_del()`.
  - Bind orchestration: `try_to_bring_up_aggregate_device()`, `component_bind_all()`, `component_unbind_all()`, `component_bind()`, `component_unbind()`.
  - Debug support under `CONFIG_DEBUG_FS`: per-aggregate status files under `debugfs/device_component`.
- Dependencies/configuration: uses device core, devres, global mutex/list management, optional OF node comparison helpers, and optional `CONFIG_DEBUG_FS`.
- Integration role: sits above normal probe order and below subsystem-specific aggregate drivers. Components register from their own probe paths; the master registers a match list and gets bound once all required components appear.
- Risks:
  - Matching is global and mutex-serialized; duplicate matches are tracked but still attach shared components to an aggregate, so caller expectations around duplicate entries matter.
  - Bind rollback is split across parent devres groups and per-component devres groups; mistakes in future changes can leak resources or over-release.
  - `component_del()` tears down the whole aggregate if the removed component was attached, so component disappearance has wide effects.
  - Matching arrays are manually reallocated and devm-owned; callers must treat `matchptr` as potentially becoming `ERR_PTR`.
- Study notes: understand two phases separately: discovery (`component_match_*`, `find_components`) and runtime bind/unbind (`component_bind_all`/`unbind_all`). The framework does not manage suspend/resume dependencies; the header comment points callers to device links for that.

## `sources/bpf-next/drivers/base/container.c`

- Purpose: defines the built-in `container` system bus/subsystem and registers it under `/sys/devices/system/container`.
- Important symbols:
  - `container_subsys`: a `struct bus_type` with `.name`/`.dev_name` set to `"container"` and minimal `.online`/`.offline` support.
  - `container_offline()`: delegates to `struct container_dev`’s optional `offline` callback.
  - `container_dev_init()`: init-time registration via `subsys_system_register()`.
- Dependencies/configuration: depends on `linux/container.h`, `base.h`, and the subsystem registration path implemented in `bus.c`.
- Integration role: concrete example of a “system subsystem” using the generic bus/subsystem machinery from `bus.c`; it plugs into device hotplug online/offline handling from `core.c`.
- Risks:
  - Very thin wrapper: almost all semantics are delegated to the container device implementation. If `offline` callbacks are missing or inconsistent, the subsystem adds little protection.
  - Since `.online` is trivially successful, any state restoration policy must live elsewhere.
- Study notes: useful as a minimal specimen for how a subsystem-style `bus_type` is declared and registered without bespoke bus logic.

## `sources/bpf-next/drivers/base/core.c`

- Purpose: main driver-core device implementation. It handles device object lifetime, sysfs/kobject integration, class/bus attachment, uevents, parent/child topology, device links and firmware-derived dependencies (`fw_devlink`), online/offline support, helper sysfs attributes, convenience device creation, shutdown ordering, and device logging/probe-error helpers.
- Important symbols:
  - Device-link/fwnode subsystem:
    - fwnode graph: `__fwnode_link_add/del`, purge/move helpers, cycle marking.
    - device-link APIs: `device_link_add()`, `device_link_del()`, `device_links_check_suppliers()`, `device_links_driver_bound()`, `device_links_no_driver()`, `device_links_unbind_consumers()`, `device_links_purge()`.
    - fw_devlink policy/config: `fw_devlink_setup`, `fw_devlink_strict_setup`, `fw_devlink_sync_state_setup`, `fw_devlink_link_device()`, `fw_devlink_drivers_done()`, `fw_devlink_probing_done()`, `wait_for_init_devices_probe()`.
  - Device core lifecycle:
    - initialization and registration: `device_initialize()`, `device_private_init()`, `device_add()`, `device_register()`.
    - teardown: `kill_device()`, `device_del()`, `device_unregister()`, `device_release()`.
    - topology helpers: `get_device_parent()`, glue-directory management, `device_move()`, child iterators and finders.
  - Sysfs/device metadata:
    - device attributes/groups helpers (`device_create_file`, `device_add_groups`, managed group addition, `uevent`, `online`, `removable`, `dev`).
    - `/sys/dev/{char,block}` entry management and class symlink creation/removal.
  - Convenience APIs: `device_create()`, `device_create_with_groups()`, `device_destroy()`, `__root_device_register()`, `root_device_unregister()`.
  - Misc helpers: device-node naming, `dev_err_probe()` / `dev_warn_probe()`, firmware node setters/getters and match helpers.
- Dependencies/configuration:
  - Broadest dependency surface in this subset: ACPI, OF, PM/runtime PM, cpufreq, software nodes, sysfs, workqueues, SRCU, notifier-like deferred probe infrastructure, devtmpfs, NUMA, DMA/SWIOTLB.
  - Several boot parameters via `early_param`: `fw_devlink`, `fw_devlink.strict`, `fw_devlink.sync_state`.
  - Some behavior depends on `CONFIG_BLOCK`, printk, arch DMA config, and `CONFIG_FW_DEVLINK_SYNC_STATE_TIMEOUT`.
- Integration role: central orchestrator used by almost every other file in this subset. `bus.c` and `class.c` provide containers; `core.c` wires actual devices into them, creates sysfs/class/bus links, triggers probing, and enforces supplier/consumer ordering.
- Risks:
  - `fw_devlink` logic is highly stateful and lock-sensitive: `fwnode_link_lock`, `device_links_lock`, SRCU, PM lock, and device lock interplay. Small changes can cause probe deadlocks, premature `sync_state()`, or cycle misclassification.
  - Managed vs stateless `device_link` semantics are nontrivial. Existing links may be upgraded, refcounted, relaxed, or dropped depending on flags and probe state.
  - `device_add()`/`device_del()` error unwinding is long and order-dependent; sysfs, PM, bus, class, fwnode, devtmpfs, and notifications must remain balanced.
  - Glue-directory cleanup addresses a documented race; any refactor around `get_device_parent()`/`cleanup_glue_dir()` must preserve that locking and kref logic.
  - `device_release()` is the final safety net for devres and release callbacks; missing `release` methods are treated as a broken device model contract.
- Study notes:
  - Read in layers: `device_initialize()` -> `device_add()`/`device_del()` first, then device links/fw_devlink, then helper APIs.
  - The `devlink_class` defined here is a sysfs representation of `struct device_link`, not networking “devlink”.
  - For dependency ordering, distinguish firmware-node links (pre-device graph hints) from actual `device_link` objects (runtime-enforced relationships).
