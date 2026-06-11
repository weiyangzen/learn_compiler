# Research: sources/bpf-next/drivers/pnp/pnpbios/Kconfig

Source group: `group-003098-0dba151fa47d`
Grouped report: `Docs/researches/groups/group-003098-0dba151fa47d_research.md`

## `sources/bpf-next/drivers/pnp/pnpbios/Kconfig`
Purpose: user-visible configuration for the legacy x86 PnP BIOS backend plus an optional procfs interface. Dependencies: `ISA && X86_32` for the backend, and `PROC_FS` for the proc interface. Integration role: fallback/legacy firmware path, with help text explicitly warning that ACPI should supersede it.
