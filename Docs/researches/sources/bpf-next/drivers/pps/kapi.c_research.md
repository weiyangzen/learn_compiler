# Research: sources/bpf-next/drivers/pps/kapi.c

Source group: `group-003112-71a1b02a8778`
Grouped report: `Docs/researches/groups/group-003112-71a1b02a8778_research.md`

## `sources/bpf-next/drivers/pps/kapi.c`
Purpose: exported kernel-facing PPS API for source drivers. Important symbols: `pps_register_source()`, `pps_unregister_source()`, `pps_event()`, `pps_add_offset()`, and default echo helper `pps_echo_client_default()`. Dependencies/integration: allocates `pps_device`, delegates char-device creation to `pps_register_cdev()`, pushes events to optional kernel consumer via `pps_kc_event()`, and wakes waiters/fasync listeners. Risks/study notes: `pps_event()` runs in IRQ context and executes echo callbacks under the device spinlock; default parameter validation is strict about time-format bits and supported capability masks.
