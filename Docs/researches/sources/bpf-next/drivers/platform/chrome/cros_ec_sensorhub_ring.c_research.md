# Research: sources/bpf-next/drivers/platform/chrome/cros_ec_sensorhub_ring.c

Source group: `group-003071-909df1dff46b`
Grouped report: `Docs/researches/groups/group-003071-909df1dff46b_research.md`

## `sources/bpf-next/drivers/platform/chrome/cros_ec_sensorhub_ring.c`
- Purpose: EC sensor FIFO consumer and timestamp-reconstruction engine for motion-sense data.
- Important symbols: `cros_ec_sensorhub_ring_fifo_enable()` toggles FIFO interrupt generation; `cros_ec_sensor_ring_median()` is an in-place quickselect median helper; `cros_ec_sensor_ring_ts_filter_update()` and `cros_ec_sensor_ring_ts_filter()` implement the “tight timestamps” EC-to-AP timebase filter; `cros_ec_sensor_ring_process_event()` decodes timestamp/ODR/flush/sample entries; `cros_ec_sensor_ring_spread_add()` and `_legacy()` interpolate batched samples; `cros_ec_sensorhub_ring_handler()` performs FIFO_INFO/FIFO_READ loops and dispatches samples to registered callbacks.
- Dependencies/configuration: depends on motion-sense FIFO commands, tracepoints from `cros_ec_sensorhub_trace.h`, notifier registration on `ec_dev->event_notifier`, and callback registration by child sensor drivers.
- Integration role: converts raw EC FIFO events into per-sensor IIO-style sample callbacks with corrected timestamps, batching interpolation, lost-sample reporting, and overflow handling.
- Risks: timestamp logic is complex and stateful; median helper mutates its input buffer by design; future timestamps are shaved back to `now` with only ratelimited warnings; tight-timestamp spreading assumes batches for one sensor are not split by same-sensor partitions around other data.
- Study notes: the key design split is `tight_timestamps` vs legacy mode. In tight mode the code reconstructs AP-time timestamps from EC IRQ/sample clocks; otherwise it uses simpler IRQ-relative arithmetic and post-batch spreading.
