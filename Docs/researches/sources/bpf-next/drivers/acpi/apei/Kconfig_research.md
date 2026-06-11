# Research: sources/bpf-next/drivers/acpi/apei/Kconfig

Source group: `group-001029-540ac749b7ac`
Grouped report: `Docs/researches/groups/group-001029-540ac749b7ac_research.md`

## `sources/bpf-next/drivers/acpi/apei/Kconfig`
Purpose: build-time configuration surface for APEI and its subfeatures.

Important symbols/configuration: top-level `ACPI_APEI`; subfeatures `ACPI_APEI_GHES`, `ACPI_APEI_PCIEAER`, `ACPI_APEI_SEA`, `ACPI_APEI_MEMORY_FAILURE`, `ACPI_APEI_EINJ`, `ACPI_APEI_EINJ_CXL`, `ACPI_APEI_GHES_NVIDIA`, `ACPI_APEI_ERST_DEBUG`. Dependencies pull in `PSTORE`, `UEFI_CPER`, `IRQ_WORK`, `GENERIC_ALLOCATOR`, `DEBUG_FS`, `CXL_BUS`, `PCIEAER`, and ARM64-specific `ARM_SDE_INTERFACE`.

Dependencies/integration: this file controls which APEI source objects in the sibling `Makefile` are compiled and whether feature-specific codepaths exist at all.

Risks: some options are `bool`, some `tristate`, and several are conditioned on other symbols with `<=` relationships for module/built-in consistency. GHES vendor and CXL injection support are explicitly platform/firmware dependent.

Study notes: `HAVE_ACPI_APEI` / `HAVE_ACPI_APEI_NMI` are capability plumbing symbols, while most user-visible choices hang off `ACPI_APEI`.
