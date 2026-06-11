# Research: sources/bpf-next/drivers/thermal/intel/int340x_thermal/acpi_thermal_rel.c

Source group: `group-003363-4472921e3793`
Grouped report: `Docs/researches/groups/group-003363-4472921e3793_research.md`

## `sources/bpf-next/drivers/thermal/intel/int340x_thermal/acpi_thermal_rel.c`
- Purpose: parses ACPI relationship tables (`_TRT`, `_ART`, `PSVT`) for kernel use and exposes them to userspace through a misc char device + ioctls.
- Key symbols: `acpi_parse_trt()`, `acpi_parse_art()`, `acpi_parse_psvt()`; `fill_trt()/fill_art()/fill_psvt()` convert ACPI handles into single-name user objects; misc device ops enforce optional exclusive open.
- Dependencies/integration: ACPI object/package parsing, `acpi_extract_package()`, `acpi_fetch_acpi_dev()`, `copy_to_user()`, `misc_register()`.
- Risks/study notes: parser is tolerant of bad entries and shrinks counts accordingly; `PSVT` supports both integer and string `limit` encodings; misc device is global and keyed by one stored `acpi_thermal_rel_handle`, so multi-device semantics are intentionally simplified.
