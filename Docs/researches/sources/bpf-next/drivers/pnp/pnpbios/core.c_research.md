# Research: sources/bpf-next/drivers/pnp/pnpbios/core.c

Source group: `group-003098-0dba151fa47d`
Grouped report: `Docs/researches/groups/group-003098-0dba151fa47d_research.md`

## `sources/bpf-next/drivers/pnp/pnpbios/core.c`
Purpose: high-level PnP BIOS protocol driver plus docking monitor. Important symbols: BIOS install-structure probe `pnpbios_probe_system()`, device-list construction `build_devlist()`, dynamic-node protocol callbacks, `pnp_dock_thread()` polling docking status, and the ACPI-based disable logic in `pnpbios_init()`. Dependencies/integration: consumes low-level BIOS calls and parser helpers, registers `pnpbios_protocol`, optionally starts procfs, and launches a kernel thread that calls `/sbin/pnpbios` for dock/undock events. Risks/study notes: this path is intentionally disabled when PNP ACPI is active; docking policy is delegated to a userspace helper, which is legacy and weakly integrated with modern driver-core eventing.
