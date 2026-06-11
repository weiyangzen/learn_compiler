# Research: sources/bpf-next/drivers/iio/dummy/iio_simple_dummy_buffer.c

Source group: `group-001944-d1a8052126d5`
Grouped report: `Docs/researches/groups/group-001944-d1a8052126d5_research.md`

## `sources/bpf-next/drivers/iio/dummy/iio_simple_dummy_buffer.c`
Triggered-buffer example for the dummy driver: `iio_simple_dummy_trigger_h()` allocates a DMA-safe scan buffer, copies active-channel values from static `fakedata[]`, pushes them with a timestamp, and notifies the trigger core when done. This file depends on IIO buffer/triggered-buffer infrastructure and the scan-index enum from the header; main risks are per-trigger allocation overhead and the fact that data source is constant/example-only, making it instructional rather than performance-oriented.
