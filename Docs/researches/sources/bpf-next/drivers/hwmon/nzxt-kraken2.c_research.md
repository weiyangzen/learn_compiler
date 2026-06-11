# Research: sources/bpf-next/drivers/hwmon/nzxt-kraken2.c

Source group: `group-001892-da64fe7972dd`
Grouped report: `Docs/researches/groups/group-001892-da64fe7972dd_research.md`

## `sources/bpf-next/drivers/hwmon/nzxt-kraken2.c`
- Purpose: HID hwmon driver for NZXT Kraken X42/X52/X62/X72 AIO coolers, consuming asynchronous status reports for coolant temperature, fan RPM, and pump RPM.
- Important symbols: `struct kraken2_priv_data` stores last sensor values and timestamp; `kraken2_raw_event()` parses report ID `0x04`; `kraken2_read()` rejects stale data after `STATUS_VALIDITY`.
- Configuration/dependencies: depends on HID raw-event delivery; no writable controls are exposed, only read-only hwmon channels with labels.
- Integration role: very thin translation layer from vendor HID telemetry to standard hwmon sysfs, while preserving `hidraw` access for existing userspace tooling.
- Risks: the device does not answer `Get_Report` for status, so the driver is entirely passive and becomes unreadable if reports stop; temperature fractional-byte interpretation is inferred rather than specified.
- Study notes: simplest of the NZXT HID drivers here; useful baseline before reading the more stateful Kraken 3 implementation.
