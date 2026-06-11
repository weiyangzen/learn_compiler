# Research: sources/bpf-next/tools/power/acpi/common/cmfsize.c

Source group: `group-004564-939cbf174f10`
Grouped report: `Docs/researches/groups/group-004564-939cbf174f10_research.md`

## `sources/bpf-next/tools/power/acpi/common/cmfsize.c`
Purpose: shared ACPICA helper to get file size from an already-open `FILE *` without disturbing the current position.

Important symbols/configuration: `cm_get_file_size()` saves `ftell()`, seeks to `SEEK_END`, reads size via `ftell()`, restores the old offset, and returns `u32` or `ACPI_UINT32_MAX` on error.

Dependencies: ACPICA headers/types and libc stdio functions.

Integration role: reused by ACPI tools when loading binary table files or reporting output sizes.

Risks/study notes: result truncates to 32 bits; large files silently wrap if the platform `long` exceeds `u32`; error detection/reporting is string-based and not errno-rich.
