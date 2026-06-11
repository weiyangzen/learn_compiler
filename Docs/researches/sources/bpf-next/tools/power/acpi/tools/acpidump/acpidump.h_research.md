# Research: sources/bpf-next/tools/power/acpi/tools/acpidump/acpidump.h

Source group: `group-004564-939cbf174f10`
Grouped report: `Docs/researches/groups/group-004564-939cbf174f10_research.md`

## `sources/bpf-next/tools/power/acpi/tools/acpidump/acpidump.h`
Purpose: central header for `acpidump`, declaring globals, action types, FADT size constants, and file/table helper APIs.

Important symbols/configuration: `_DECLARE_GLOBALS` controls `EXTERN`/`INIT_GLOBAL`; global flags include `gbl_summary_mode`, `gbl_binary_mode`, `gbl_dump_customized_tables`, `gbl_do_not_dump_xsdt`, `gbl_rsdp_base`; action kinds are `AP_DUMP_ALL_TABLES`, `AP_DUMP_TABLE_BY_*`; FADT offset-based size guards protect DSDT/FACS/X* address access.

Dependencies: ACPICA headers `accommon.h`, `actables.h`, `acapps.h`.

Integration role: shared contract across `apmain`, `apdump`, `apfiles`, and Linux OSL code.

Risks/study notes: global-state design simplifies old ACPICA code but makes side effects pervasive; FADT size macros are critical to avoiding out-of-bounds access in firmware tables.
