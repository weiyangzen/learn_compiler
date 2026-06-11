# Research: sources/bpf-next/drivers/iio/industrialio-event.c

Source group: `group-001951-b8ccde65f92a`
Grouped report: `Docs/researches/groups/group-001951-b8ccde65f92a_research.md`

## `sources/bpf-next/drivers/iio/industrialio-event.c`
- Purpose: event queueing, event char-fd handling, and dynamic sysfs generation for per-channel event configuration/value attributes.
- Important symbols: internal `struct iio_event_interface`, `iio_push_event()`, `iio_event_getfd()`, event sysfs handlers (`iio_ev_state_*`, `iio_ev_value_*`, `iio_ev_label_show()`), and registration helpers `iio_device_register_eventset()` / `iio_device_unregister_eventset()`.
- Dependencies/configuration: uses `kfifo` for fixed-size event buffering, waitqueues for blocking reads/poll, ioctl handler registration into the core device, and event callback methods from `indio_dev->info` (`read_event_config`, `write_event_value`, etc.).
- Integration role: supplies both userspace data plane for event records and control plane for event-related sysfs attributes; integrates with core device registration and teardown.
- Risks: `iio_push_event()` silently drops events if no event interface exists or if the FIFO is full; comment requires callers not to invoke it concurrently per device; only one userspace event fd is allowed at a time via the busy bit.
- Study notes: sysfs event attribute names are constructed from event type, direction, and info enums; ioctl `IIO_GET_EVENT_FD_IOCTL` is the bridge from the main device fd to the dedicated anon-inode event fd.
