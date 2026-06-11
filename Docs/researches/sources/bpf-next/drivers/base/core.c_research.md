# Research: sources/bpf-next/drivers/base/core.c

Source group: `group-001053-fa998e4598dd`
Grouped report: `Docs/researches/groups/group-001053-fa998e4598dd_research.md`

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
