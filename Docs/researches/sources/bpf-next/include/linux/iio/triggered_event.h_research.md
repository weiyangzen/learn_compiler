# Research: sources/bpf-next/include/linux/iio/triggered_event.h

Source group: `group-003765-66debb9ff045`
Grouped report: `Docs/researches/groups/group-003765-66debb9ff045_research.md`

## `sources/bpf-next/include/linux/iio/triggered_event.h`
Purpose: helper API for trigger-driven IIO event devices rather than sample buffers.  
Important symbols: `iio_triggered_event_setup()` and cleanup.  
Dependencies/integration: niche path for event-only hardware that still wants trigger core infrastructure.  
Risks/study notes: very small surface; semantics depend on IIO event mode described in `iio.h`.
