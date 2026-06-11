# Research: sources/bpf-next/drivers/parport/procfs.c

Source group: `group-002944-94c11ed5645f`
Grouped report: `Docs/researches/groups/group-002944-94c11ed5645f_research.md`

## `sources/bpf-next/drivers/parport/procfs.c`
- Purpose: sysctl/proc exposure for parport runtime state and defaults, including per-port hardware metadata, active-device reporting, autoprobe strings, and per-device timeslice tuning.
- Important symbols/config: read handlers `do_active_device()`, `do_autoprobe()`, `do_hardware_*()` back the sysctl entries. Templates `parport_sysctl_template`, `parport_device_sysctl_template`, and `parport_default_sysctl_table` define the exported nodes under `dev/parport/...`.
- Dependencies/integration: depends on both `CONFIG_SYSCTL` and `CONFIG_PROC_FS`; otherwise stubbed registration functions become no-ops. It also initializes and tears down the parport bus wrapper via `parport_bus_init()` / `parport_bus_exit()`, so this file is part of user-visible registration, not just diagnostics.
- Risks/study notes: this is legacy sysctl-style proc plumbing with fixed-size local buffers and single-read `ppos` semantics. `do_autoprobe()` reports the parsed `probe_info` populated by `probe.c`, so those two files form one visible device-identification path.
