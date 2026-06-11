# Research: sources/bpf-next/drivers/acpi/nhlt.c

Source group: `group-001033-764b7855e8f0`
Grouped report: `Docs/researches/groups/group-001033-764b7855e8f0_research.md`

## `sources/bpf-next/drivers/acpi/nhlt.c`
- Purpose: lightweight helper library around the ACPI NHLT audio table for global table acquisition, endpoint lookup, format-config lookup, and digital microphone count inference.
- Important symbols/config: global `acpi_gbl_nhlt` with `empty_nhlt` fallback; exported APIs `acpi_nhlt_get_gbl_table()`, `acpi_nhlt_find_endpoint()`, `acpi_nhlt_find_fmtcfg()`, and `acpi_nhlt_endpoint_mic_count()`.
- Dependencies/integration, risks, study notes: depends on `acpi/nhlt.h` iterator/layout macros and is intentionally read-only; current search is limited to table index 0, missing/short capability blobs fall back to channel-count heuristics, and vendor mic-array validation is purely size-based.
