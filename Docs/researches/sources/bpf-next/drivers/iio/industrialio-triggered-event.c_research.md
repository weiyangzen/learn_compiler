# Research: sources/bpf-next/drivers/iio/industrialio-triggered-event.c

Source group: `group-001951-b8ccde65f92a`
Grouped report: `Docs/researches/groups/group-001951-b8ccde65f92a_research.md`

## `sources/bpf-next/drivers/iio/industrialio-triggered-event.c`
- Purpose: tiny helper for drivers that want triggered events, bundling pollfunc allocation and mode-bit management.
- Important symbols: `iio_triggered_event_setup()` and `iio_triggered_event_cleanup()`.
- Dependencies/configuration: depends on `iio_alloc_pollfunc()`, `iio_dealloc_pollfunc()`, `iio_device_id()`, and trigger-consumer infrastructure.
- Integration role: driver convenience wrapper used before device registration to allocate `pollfunc_event` and mark `INDIO_EVENT_TRIGGERED`; cleanup reverses only those local effects.
- Risks: setup only allocates/configures the pollfunc and mode bit; it does not attach the trigger itself, so callers still depend on the wider registration/trigger core flow.
- Study notes: this file is intentionally narrow. It is best read as a thin adapter over the general trigger machinery rather than an independent subsystem.
