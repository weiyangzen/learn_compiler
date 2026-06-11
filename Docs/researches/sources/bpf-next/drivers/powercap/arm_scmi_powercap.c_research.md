# Research: sources/bpf-next/drivers/powercap/arm_scmi_powercap.c

Source group: `group-003111-d7226dcae3b5`
Grouped report: `Docs/researches/groups/group-003111-d7226dcae3b5_research.md`

## `sources/bpf-next/drivers/powercap/arm_scmi_powercap.c`
- Purpose/integration: SCMI protocol frontend that maps firmware-advertised powercap domains into Linux `powercap` zones/constraints under control type `"arm-scmi"`; supports measurement, enable/disable, power-cap setting, and PAI time window management.
- Key points/risks: each `scmi_powercap_zone` wraps SCMI domain metadata and registers recursively from roots downward while tracking `height` so teardown can run leaf-first. Unsupported “abstract power scale” domains are marked invalid and only safely skipped if leaves; failure to register a non-leaf invalid/internal node aborts and unregisters everything.
