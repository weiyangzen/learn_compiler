# Research: sources/bpf-next/drivers/platform/mellanox/mlxreg-hotplug.c

Source group: `group-003074-56b1fa31b4a9`
Grouped report: `Docs/researches/groups/group-003074-56b1fa31b4a9_research.md`

## `sources/bpf-next/drivers/platform/mellanox/mlxreg-hotplug.c`
- Purpose: Generic Mellanox regmap-driven hotplug manager that watches aggregation/status/event/mask registers, exports status via hwmon/sysfs, emits uevents, and creates/destroys underlying I2C or platform devices.
- Important symbols:
  - `struct mlxreg_hotplug_priv_data` stores regmap, platform hotplug description, IRQ/workqueue state, and generated hwmon attributes.
  - Device lifecycle helpers: `mlxreg_hotplug_device_create()` / `mlxreg_hotplug_device_destroy()`.
  - Attribute generation: `mlxreg_hotplug_attr_init()` builds read-only sysfs sensors from `mlxreg_core_item` / `mlxreg_core_data`.
  - Event processing:
    - normal topology groups: `mlxreg_hotplug_work_helper()`
    - health groups: `mlxreg_hotplug_health_work_helper()`
    - top-level aggregator walker: `mlxreg_hotplug_work_handler()`
  - IRQ setup/teardown: `mlxreg_hotplug_set_irq()` and `mlxreg_hotplug_unset_irq()`.
- Dependencies/configuration:
  - Consumes `struct mlxreg_core_hotplug_platform_data` from parent platform devices.
  - Depends on `regmap`, hwmon, i2c core, and optional notifier callbacks in `mlxreg_core_data`.
- Integration role:
  - Core reusable infrastructure used by platform-specific drivers like `mlxreg-dpu.c`, `mlxreg-lc.c`, and `nvsw-sn2201.c`.
  - Bridges hardware interrupt bits to dynamic child-device population.
- Risks:
  - The “not asserted” retry logic is intentionally complex; missed or bouncing signals can be hard to reason about.
  - Event handling masks/unmasks registers aggressively; regmap failures can leave interrupts disabled.
  - Device creation paths combine uevents, I2C adapter lookup, child device registration, and optional user callbacks, so partial-failure cleanup is important.
- Study notes:
  - The key abstraction is that `mlxreg_core_item` encodes one interrupt/status group and `mlxreg_core_data` encodes each bit-driven child or sensor inside that group.
  - `item->inversed` flips attach/detach semantics for presence-low signals.
