# Research: sources/bpf-next/include/linux/hid-sensor-hub.h

Source group: `group-003761-805f7e474c15`
Grouped report: `Docs/researches/groups/group-003761-805f7e474c15_research.md`

## `sources/bpf-next/include/linux/hid-sensor-hub.h`
- Purpose: public kernel API for HID sensor hub core and sensor clients, especially the IIO-facing sensor stack.
- Important symbols: metadata structs (`hid_sensor_hub_attribute_info`, `sensor_hub_pending`, `hid_sensor_hub_device`, `hid_sensor_hub_callbacks`, `hid_sensor_common`), callback registration APIs, synchronous/asynchronous raw reads, feature get/set helpers, and common attribute helpers like `hid_sensor_parse_common_attributes`.
- Dependencies/integration: depends on HID core, sensor usage IDs, IIO, triggers, completions, mutexes, and workqueues; this is the central contract between the generic HID sensor hub core and per-sensor drivers.
- Risks: `sensor_hub_pending` suggests only one outstanding sync read slot per hub device; concurrency and callback ordering matter. Raw-value reads and scale/exponent conversions are caller-visible correctness points, especially with signed extension and HID unit exponent encoding.
- Study notes: `hid_sensor_convert_exponent()` is the key inline normalization helper; `hid_sensor_common` shows what “common attributes” mean operationally: poll interval, report/power state, sensitivity, latency, trigger, and timestamp scaling.
