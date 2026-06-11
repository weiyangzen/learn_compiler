# Research: sources/bpf-next/drivers/acpi/dptf/dptf_pch_fivr.c

Source group: `group-001031-c2b46ce883b1`
Grouped report: `Docs/researches/groups/group-001031-c2b46ce883b1_research.md`

## `sources/bpf-next/drivers/acpi/dptf/dptf_pch_fivr.c`
- DPTF participant driver for PCH FIVR controls; it validates `PTYP == 0x05`, then exposes a sysfs group for reading/writing ACPI method-backed FIVR switching-frequency properties.
- Important symbols are `struct pch_fivr_resp`, `pch_fivr_read()` using `acpi_extract_package()` on `status/result`, macro-generated sysfs handlers for `GFC0/GFC1/GEMI/GFCS/GFFS` and `RFC0/RFC1`, and the ACPI ID table for multiple `INTC10xx` devices.
- Integration/risk notes: it is a thin ACPI-method wrapper with little policy, depends on `platform_device` + ACPI companion binding, and uses generic `sprintf`/coarse error returns, so attribute formatting and diagnostic fidelity are minimal.
