# Research: sources/bpf-next/drivers/acpi/nfit/nfit.h

Source group: `group-001033-764b7855e8f0`
Grouped report: `Docs/researches/groups/group-001033-764b7855e8f0_research.md`

## `sources/bpf-next/drivers/acpi/nfit/nfit.h`
- Purpose: shared NFIT driver contract header for UUIDs, DSM command masks, ARS/scrub enums, per-table/per-DIMM runtime structs, and exported cross-file interfaces.
- Important symbols/config: UUID strings and `enum nfit_uuids`, Intel command-mask macros, `struct nfit_mem`, `struct nfit_spa`, `struct acpi_nfit_desc`, scrub flags, `NFIT_DIMM_ID_LEN`, and helpers `__to_nfit_memdev()` / `to_acpi_desc()`.
- Dependencies/integration, risks, study notes: this file ties together `core.c`, `intel.c`, and `mce.c`; a lot of behavior depends on implicit bit positions and family-to-UUID aliasing, so when studying call paths it is worth resolving masks/enums here first.
