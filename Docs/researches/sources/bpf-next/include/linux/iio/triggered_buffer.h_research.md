# Research: sources/bpf-next/include/linux/iio/triggered_buffer.h

Source group: `group-003765-66debb9ff045`
Grouped report: `Docs/researches/groups/group-003765-66debb9ff045_research.md`

## `sources/bpf-next/include/linux/iio/triggered_buffer.h`
Purpose: helper API for setting up IIO triggered buffers.  
Important symbols: `iio_triggered_buffer_setup_ext()`, cleanup, and devm wrappers; setup includes handler pair, buffer direction, buffer ops, and optional attributes.  
Dependencies/integration: sits between IIO devices, triggers, and buffer core; standard way to wire trigger-driven sampling.  
Risks/study notes: direction defaults to input via macro, but the `_ext` form exposes output use too; drivers must align channel scan layout with handler-produced samples.
