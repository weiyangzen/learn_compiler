# Research: sources/bpf-next/drivers/base/bus.c

Source group: `group-001053-fa998e4598dd`
Grouped report: `Docs/researches/groups/group-001053-fa998e4598dd_research.md`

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
