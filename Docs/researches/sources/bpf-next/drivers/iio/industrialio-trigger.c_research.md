# Research: sources/bpf-next/drivers/iio/industrialio-trigger.c

Source group: `group-001951-b8ccde65f92a`
Grouped report: `Docs/researches/groups/group-001951-b8ccde65f92a_research.md`

## `sources/bpf-next/drivers/iio/industrialio-trigger.c`
- Purpose: trigger core for registration, trigger-to-consumer attachment, sub-IRQ fanout, trigger polling, trigger sysfs, and trigger object lifetime management.
- Important symbols: global trigger list and IDA, `iio_trigger_register()/unregister()`, `iio_trigger_poll()` / `_nested()`, `iio_trigger_attach_poll_func()` / `detach`, `iio_trigger_set_immutable()`, `current_trigger` sysfs handlers, trigger allocation APIs `__iio_trigger_alloc()` / `__devm_iio_trigger_alloc()`, and own-device validation helpers.
- Dependencies/configuration: uses IRQ descriptor allocation for `CONFIG_IIO_CONSUMERS_PER_TRIGGER` sub-IRQs, `iio_poll_func`, module refs on consuming drivers, and the core device sysfs-group registration path.
- Integration role: bridges concrete trigger producers with IIO devices that consume them, including both buffered data paths and triggered-event paths.
- Risks: duplicate trigger names are rejected only after `device_add()`, so registration has a two-step rollback path; `iio_trigger_poll()` assumes hardirq context and only runs when `use_count` is zero; attach/detach correctness depends on balanced module refs and IRQ allocation; one trigger can multiplex only up to `CONFIG_IIO_CONSUMERS_PER_TRIGGER`.
- Study notes: the sub-IRQ pool is the key implementation detail: one hardware/software trigger fans out to multiple consumer pollfunc IRQs. `current_trigger_store()` validates both device-side and trigger-side constraints before swapping refs.
