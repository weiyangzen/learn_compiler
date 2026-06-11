# Research: sources/bpf-next/drivers/base/class.c

Source group: `group-001053-fa998e4598dd`
Grouped report: `Docs/researches/groups/group-001053-fa998e4598dd_research.md`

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
