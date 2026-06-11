# Research: sources/bpf-next/drivers/dma/idxd/sysfs.c

Source group: `group-001264-c46a76dfbe29`
Grouped report: `Docs/researches/groups/group-001264-c46a76dfbe29_research.md`

## `sources/bpf-next/drivers/dma/idxd/sysfs.c`
Purpose: exports IDXD device, group, engine, and work-queue configuration/state through sysfs and registers the corresponding config devices.

Important symbols/configuration:
- Device types with release hooks: `idxd_engine_device_type`, `idxd_group_device_type`, `idxd_wq_device_type`, `dsa_device_type`, `iax_device_type`.
- Many show/store attributes for engines (`group_id`), groups (read buffer/token settings, traffic classes, progress limits), WQs (mode, size, priority, BOF, type, name, ATS/PRS, occupancy, op_config, driver_name), and device-wide state/capabilities.
- Visibility filters: `idxd_group_attr_visible()`, `idxd_wq_attr_visible()`, `idxd_device_attr_visible()` hide unsupported features based on hardware capability bits or device type.
- Registration helpers: `idxd_register_devices()`, `idxd_unregister_devices()`, plus internal engine/group/WQ registration loops.

Dependencies:
- Uses `idxd.h` conversion helpers like `confdev_to_wq/group/engine/idxd`.
- Consumes capability data decoded elsewhere (`idxd->hw.*`, `idxd->data->type`, `idxd->flags`, `idxd->state`).
- Uses `registers.h` for occupancy MMIO access and version/type constants.

Integration role:
- Main user/admin control surface for configuring queues/groups before enabling the device.
- Also defines teardown ownership for allocated config-device objects.

Risks:
- Many store paths mutate in-memory config only; hardware programming happens elsewhere, so userspace must understand enabled/disabled state gating.
- Several deprecated token attributes alias newer read-buffer naming; compatibility is maintained but adds duplicated paths.
- Cleanup code in registration failure paths is delicate; review loop indices carefully if modifying.
- String setters use `sprintf` into fixed buffers after length checks and trimming; safe as written but easy to regress.

Study notes:
- A lot of policy lives here: what can change only when disabled, what is unsupported on IAX, and what visibility depends on hardware generation.
- The config device hierarchy is as important as the individual attributes.
