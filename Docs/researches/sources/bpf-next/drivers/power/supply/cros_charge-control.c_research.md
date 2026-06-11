# Research: sources/bpf-next/drivers/power/supply/cros_charge-control.c

Source group: `group-003105-f926060856c1`
Grouped report: `Docs/researches/groups/group-003105-f926060856c1_research.md`

## `sources/bpf-next/drivers/power/supply/cros_charge-control.c`
- ChromeOS EC extension driver that does not create a battery itself; it attaches charge-behaviour and threshold properties onto an existing battery via the ACPI battery hook and `power_supply_register_extension()`.
- Key logic lives in `struct cros_chctl_priv`, `cros_chctl_configure_ec()`, and the versioned `power_supply_ext` descriptors: EC API v1 exposes only `CHARGE_BEHAVIOUR`, v2 adds end-threshold, and v3 adds both start/end thresholds, with driver-side caching because EC/sysfs semantics do not round-trip cleanly.
- Dependencies are `cros_ec_cmd`, ACPI battery hooks, DMI gating for Framework machines, and ChromeOS EC command-version discovery; important risks are cached state drifting from firmware changes made outside the driver, only light validation of `CHARGE_BEHAVIOUR` writes, and version-dependent threshold semantics that differ between v2 and v3.
