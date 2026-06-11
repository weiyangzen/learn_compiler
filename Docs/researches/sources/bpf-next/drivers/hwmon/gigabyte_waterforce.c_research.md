# Research: sources/bpf-next/drivers/hwmon/gigabyte_waterforce.c

Source group: `group-001884-b9e28aaead2b`
Grouped report: `Docs/researches/groups/group-001884-b9e28aaead2b_research.md`

## `sources/bpf-next/drivers/hwmon/gigabyte_waterforce.c`
Purpose: HID hwmon driver for Gigabyte AORUS Waterforce X240/X280/X360 AIO coolers, exposing coolant temperature, fan RPM, pump RPM, and duty-cycle-derived PWM readings.

Important symbols/configuration: `struct waterforce_data` holds cached sensor values, a shared report buffer, firmware version, and synchronization primitives; `get_status_cmd`/`get_firmware_ver_cmd` define the two device transactions; `STATUS_VALIDITY` caches status for 2 seconds; `waterforce_raw_event()` parses inbound HID reports and completes waiters; `waterforce_debugfs_init()` exposes `firmware_version` only if the read succeeded.

Dependencies/integration: built on HID (`hid_parse`, `hid_hw_start/open`, `raw_event`) and hwmon `hwmon_device_register_with_info()`. It deliberately enables `HID_CONNECT_HIDRAW` so existing userspace tooling can keep using hidraw while the kernel driver also consumes reports.

Risks: status freshness depends on async HID events arriving within the timeout; shared completion state is carefully guarded with both mutexes and a spinlock, so concurrency bugs here would be subtle. `waterforce_raw_event()` assumes the incoming packet is large enough for all hard-coded offsets. Debugfs is optional and only reflects the last parsed firmware response.

Study notes: good example of a hwmon driver layered over an event-driven transport rather than direct register reads. The main flow is `read -> waterforce_get_status() -> send command -> wait for completion -> parse cached values`.
