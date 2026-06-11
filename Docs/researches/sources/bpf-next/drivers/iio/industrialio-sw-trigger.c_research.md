# Research: sources/bpf-next/drivers/iio/industrialio-sw-trigger.c

Source group: `group-001951-b8ccde65f92a`
Grouped report: `Docs/researches/groups/group-001951-b8ccde65f92a_research.md`

## `sources/bpf-next/drivers/iio/industrialio-sw-trigger.c`
- Purpose: software-trigger analogue of `industrialio-sw-device.c`, using configfs to register trigger types and instantiate software triggers.
- Important symbols: `iio_register_sw_trigger_type()` / `iio_unregister_sw_trigger_type()`, `iio_sw_trigger_create()` / `iio_sw_trigger_destroy()`, and configfs ops `trigger_make_group()` / `trigger_drop_group()`.
- Dependencies/configuration: same configfs root subsystem, module refcounting, and per-type trigger probe/remove ops.
- Integration role: creates `/config/iio/triggers/<type>/<instance>` backed software triggers usable by the wider trigger subsystem.
- Risks: better error rollback than the software-device version: if configfs default-group registration fails, this file removes the type from the global list before returning; only exact type-name matches are accepted.
- Study notes: structurally almost identical to the software-device module, so differences are mostly in object types and the explicit rollback path on registration failure.
