# Research: sources/bpf-next/drivers/iio/dummy/iio_simple_dummy_events.c

Source group: `group-001944-d1a8052126d5`
Grouped report: `Docs/researches/groups/group-001944-d1a8052126d5_research.md`

## `sources/bpf-next/drivers/iio/dummy/iio_simple_dummy_events.c`
Fake event support for the dummy driver, consuming IRQs from `iio_dummy_evgen` and translating `regs->reg_data` values into IIO event codes with cached thresholds and enable bits. Important paths are `iio_simple_dummy_events_register()` requesting a threaded IRQ, `iio_simple_dummy_get_timestamp()` capturing event time in the hard IRQ handler, and `iio_simple_dummy_event_handler()` dispatching voltage/activity/steps events; risks are global shared event-enable state across multiple logical event kinds and intentionally simplified validation/caching.
