# Research: sources/bpf-next/drivers/iio/light/hid-sensor-prox.c

Source group: `group-001953-9f37a77d94d5`
Grouped report: `Docs/researches/groups/group-001953-9f37a77d94d5_research.md`

## `sources/bpf-next/drivers/iio/light/hid-sensor-prox.c`
- Purpose: HID sensor-hub IIO driver for human presence/proximity/attention sensors, exposing whichever HID usages are present as IIO channels with buffered output.
- Important symbols/config: `prox_usage_ids[]` enumerates presence, proximity, and attention; `prox_parse_report()` builds channels dynamically and stores per-channel scale metadata; attention values are multiplied by 100 in both direct reads and buffered capture.
- Dependencies/integration: same HID sensor common/trigger infrastructure as the ALS driver, dynamic scan masks, sensor-hub callbacks, and platform IDs `HID-SENSOR-200011` / `HID-SENSOR-LISS-0226`.
- Risks/study notes: the channel set is report-dependent and may be smaller than the static max; there is no timestamp channel in the scan layout, only the channel value array; like the ALS HID driver, raw-data casting assumes the hub-delivered buffer format is already suitable.
