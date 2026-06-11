# Research: sources/bpf-next/drivers/pnp/driver.c

Source group: `group-003098-0dba151fa47d`
Grouped report: `Docs/researches/groups/group-003098-0dba151fa47d_research.md`

## `sources/bpf-next/drivers/pnp/driver.c`
Purpose: bus matching, probing, removal, suspend/resume, and ID matching for the PnP bus. Important symbols: `compare_pnp_id()` with `X` wildcards and `ANYDEVS`, `pnp_device_probe()` auto-activating or disabling resources based on driver flags, `pnp_bus_type`, and `pnp_register_driver()`. Dependencies/integration: sits between generic driver-core events and protocol operations like `pnp_activate_dev()`, `pnp_stop_dev()`, and protocol suspend/resume. Risks/study notes: wildcard matching only applies to the last four characters after the vendor prefix; failed probe after activation does not explicitly roll back resource programming beyond detaching the PnP device.
