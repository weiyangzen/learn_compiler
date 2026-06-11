# Research: sources/bpf-next/drivers/hwmon/hp-wmi-sensors.c

Source group: `group-001884-b9e28aaead2b`
Grouped report: `Docs/researches/groups/group-001884-b9e28aaead2b_research.md`

## `sources/bpf-next/drivers/hwmon/hp-wmi-sensors.c`
Purpose: complex hwmon driver that discovers HP business-class numeric sensors via WMI/ACPI, exposes them as hwmon channels, and optionally maps WMI events into hwmon alarm/intrusion state plus debugfs introspection.

Important symbols/configuration: `struct hp_wmi_numeric_sensor`, `hp_wmi_platform_events`, and `hp_wmi_event` mirror WMI object layouts; `check_numeric_sensor_wobj()` and `populate_numeric_sensor_from_wobj()` handle both old and new HP numeric-sensor schema variants; `classify_numeric_sensor()` maps WMI sensor metadata to hwmon temp/in/curr/fan types; `find_event_attributes()` and `hp_wmi_notify()` match platform events to hwmon alarm semantics; `make_chip_info()` dynamically builds the `hwmon_chip_info`.

Dependencies/integration: depends on WMI block queries, ACPI package parsing, UTF-16/raw-buffer string decoding, debugfs, and hwmon core. It registers as a WMI driver keyed by `HP_WMI_NUMERIC_SENSOR_GUID`, optionally installs a notify handler on `HP_WMI_EVENT_GUID`, and uses debugfs to expose raw-ish metadata for each WMI sensor/event instance.

Risks: the code is heavily schema- and string-pattern-dependent because HP firmware varies; many classification/matching decisions are heuristic (`CPU Temperature`, `Thermal Critical`, `Stall`, etc.). Event-to-sensor correlation is best-effort and may fail silently on unexpected naming. Polling and event handling both mutate shared state under a mutex, so logic is careful but nontrivial.

Study notes: this is the most architecture-heavy file in the set. Trace it as three layers: WMI object validation/parsing, sensor/event classification, then dynamic hwmon channel construction plus event-backed alarm state.
