# Research: sources/bpf-next/drivers/media/v4l2-core/v4l2-i2c.c

Source group: `group-002272-7d3d09e22b14`
Grouped report: `Docs/researches/groups/group-002272-7d3d09e22b14_research.md`

## `sources/bpf-next/drivers/media/v4l2-core/v4l2-i2c.c`
- Purpose: helper layer for I2C-backed V4L2 subdevices: naming, init, dynamic instantiation, address helpers, and tuner probe-address tables.
- Important symbols: `v4l2_i2c_subdev_init()`, `v4l2_i2c_subdev_set_name()`, `v4l2_i2c_subdev_unregister()`, `v4l2_i2c_new_subdev_board()`, `v4l2_i2c_new_subdev()`, `v4l2_i2c_subdev_addr()`, `v4l2_i2c_tuner_addrs()`.
- Dependencies: Linux I2C core, firmware-node presence checks, module loading (`request_module()` / `try_module_get()`), and `__v4l2_device_register_subdev()`.
- Integration role: bridge drivers can create/register legacy I2C subdevs with minimal boilerplate and avoid duplicating common module-ref and naming logic.
- Risks: explicit unregister is intentionally skipped for DT/ACPI-described devices because the helper did not create them; mixing dynamically created and firmware-created clients requires understanding that distinction.
- Study notes: `v4l2_i2c_new_subdev_board()` front-loads module loading before client creation specifically to avoid delayed driver binding races.
