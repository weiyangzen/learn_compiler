# Research: sources/bpf-next/drivers/acpi/proc.c

Source group: `group-001034-dc48b737b2ed`
Grouped report: `Docs/researches/groups/group-001034-dc48b737b2ed_research.md`

## `sources/bpf-next/drivers/acpi/proc.c`
Purpose: Implements `/proc/acpi/wakeup`, exposing ACPI wake-capable devices and allowing wake-enable toggling.

Important symbols/configuration:
- `acpi_system_wakeup_device_seq_show()` prints bus ID, sleep state, enable status, and linked physical device nodes.
- `acpi_system_write_wakeup_device()` parses up to 4 chars and toggles wake on matching ACPI bus ID.
- Proc ops are registered by `acpi_sleep_proc_init()`.

Dependencies/integration:
- Reads from `acpi_wakeup_device_list` under `acpi_device_lock`.
- Uses ACPI device↔physical device links and standard wakeup helpers: `device_can_wakeup()`, `device_set_wakeup_enable()`.

Risks:
- User input matching is only first 4 chars of bus ID.
- Writes toggle current state rather than accepting explicit enable/disable commands.
- If an ACPI node lacks a wake-capable primary device, code falls back to linked physical devices.

Study notes:
- Output marks ACPI-valid wake devices with `*`.
- When a device has multiple physical nodes, the proc output emits multiple lines under one ACPI device entry.
- This is an old procfs control surface layered over newer device wakeup APIs.
