# Research: sources/bpf-next/drivers/acpi/tiny-power-button.c

Source group: `group-001036-2f8062dbe2c5`
Grouped report: `Docs/researches/groups/group-001036-2f8062dbe2c5_research.md`

## `sources/bpf-next/drivers/acpi/tiny-power-button.c`
- Purpose: minimal ACPI power-button driver that turns button events into a signal sent to init instead of the richer standard button stack.
- Important symbols/configuration: module param `power_signal` defaults from `CONFIG_ACPI_TINY_POWER_BUTTON_SIGNAL`; probe installs either a fixed-event handler for fixed power button devices or an ACPI notify handler for namespace devices; event path ultimately calls `kill_cad_pid(power_signal, 1)`.
- Dependencies/integration: matches `ACPI_BUTTON_HID_POWER` and `ACPI_BUTTON_HID_POWERF`, uses ACPICA fixed-event/notify APIs, and waits for async callbacks to flush on remove.
- Risks/study notes: functionality is intentionally tiny and policy-heavy: every event becomes a signal to PID 1; handler defers fixed-event delivery via `acpi_os_execute()` to run in notify context rather than interrupt context.
