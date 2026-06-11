# Research: sources/bpf-next/drivers/media/v4l2-core/v4l2-device.c

Source group: `group-002272-7d3d09e22b14`
Grouped report: `Docs/researches/groups/group-002272-7d3d09e22b14_research.md`

## `sources/bpf-next/drivers/media/v4l2-core/v4l2-device.c`
- Purpose: lifecycle glue for `struct v4l2_device` and attached `struct v4l2_subdev`, including registration, naming, reference counting, disconnection, and subdev node creation.
- Important symbols: `v4l2_device_register()`, `v4l2_device_unregister()`, `__v4l2_device_register_subdev()`, `__v4l2_device_register_subdev_nodes()`, `v4l2_device_unregister_subdev()`, `v4l2_device_put()`, `v4l2_device_set_name()`.
- Dependencies: core device model (`get_device()`, `dev_set_drvdata()`), V4L2 ctrl aggregation (`v4l2_ctrl_add_handler()`), media controller entity registration under `CONFIG_MEDIA_CONTROLLER`, and bus-specific teardown via `v4l2_i2c_subdev_unregister()` / `v4l2_spi_subdev_unregister()`.
- Integration role: this is the hub that binds bridge drivers to subdevs, keeps module refs alive, publishes per-subdev `/dev/v4l-subdev*` nodes, and tears the graph down in the right order.
- Risks: registration error paths are subtle because module refs, media entities, internal callbacks, and device nodes are all conditionally acquired; the cleanup loop in `__v4l2_device_register_subdev_nodes()` assumes successful registrations are contiguous from list start.
- Study notes: watch `sd->owner_v4l2_dev` semantics closely; it avoids double module pinning when a bridge and subdev share the same module owner.
