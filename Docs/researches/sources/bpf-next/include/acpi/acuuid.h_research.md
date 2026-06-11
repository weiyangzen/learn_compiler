# Research: sources/bpf-next/include/acpi/acuuid.h

Source group: `group-003711-a84ba9915183`
Grouped report: `Docs/researches/groups/group-003711-a84ba9915183_research.md`

## `sources/bpf-next/include/acpi/acuuid.h`
- Purpose: standalone list of ACPI-related UUID/GUID string literals used by device properties, NFIT, TPM, processor properties, and miscellaneous firmware interfaces.
- Important symbols: named string constants like `UUID_GPIO_CONTROLLER`, `UUID_NFIT_DIMM`, `UUID_CACHE_PROPERTIES`, `UUID_DEVICE_PROPERTIES`.
- Dependencies/integration: intentionally standalone, with no ACPICA type dependencies; consumers compare these string UUIDs against firmware-provided identifiers in ACPI methods/tables.
- Risks/study notes: this is data-only, but correctness is entirely identifier fidelity, so accidental edits are ABI-breaking. Useful as a lookup index when reading AML or table consumers that key off UUID strings.
