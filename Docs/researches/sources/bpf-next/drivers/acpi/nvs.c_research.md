# Research: sources/bpf-next/drivers/acpi/nvs.c

Source group: `group-001033-764b7855e8f0`
Grouped report: `Docs/researches/groups/group-001033-764b7855e8f0_research.md`

## `sources/bpf-next/drivers/acpi/nvs.c`
- Purpose: registers ACPI NVS memory regions and, when ACPI sleep is enabled, allocates/save/restores their contents across suspend/resume.
- Important symbols/config: `acpi_nvs_register()`, `acpi_nvs_for_each_region()`, and under `CONFIG_ACPI_SLEEP` the `suspend_nvs_*` lifecycle over `struct nvs_page`.
- Dependencies/integration, risks, study notes: depends on ACPI sleep infrastructure and iomem mapping helpers from the ACPI core; the implementation chunks unaligned regions into page-backed save records, and the save path mixes `acpi_os_get_iomem()` with `acpi_os_ioremap()` fallback, so mapping lifetime/cleanup is the main study point.
