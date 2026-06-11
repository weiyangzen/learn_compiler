# Research: sources/bpf-next/drivers/acpi/nfit/core.c

Source group: `group-001033-764b7855e8f0`
Grouped report: `Docs/researches/groups/group-001033-764b7855e8f0_research.md`

## `sources/bpf-next/drivers/acpi/nfit/core.c`
- Purpose: main ACPI NFIT/libnvdimm driver core; parses NFIT subtables, translates ACPI DSMs to libnvdimm commands, registers DIMMs/regions, exposes sysfs, handles notifications, and runs ARS poison scrubbing.
- Important symbols/config: module params `force_enable_dimms`, `disable_vendor_specific`, `override_dsm_mask`, `default_dsm_family`, `no_init_ars`, `force_labels`; globals `acpi_descs`, `acpi_desc_lock`, `nfit_wq`; key entry points `acpi_nfit_ctl()`, `acpi_nfit_init()`, `acpi_nfit_desc_init()`, `acpi_nfit_shutdown()`, plus the `add_*()` NFIT table loaders and ARS state machine helpers.
- Dependencies/integration, risks, study notes: tightly coupled to ACPI NFIT table layouts, `_DSM` / `_LS{I,R,W}` methods, libnvdimm region/DIMM registration, and Intel hooks from `intel.c`; visible risk areas are firmware-trust-heavy buffer/status handling, unsupported NFIT deletions on updates, concurrent ARS/workqueue state, and lots of bitmask/protocol branching worth tracing from `acpi_nfit_ctl()` outward.
