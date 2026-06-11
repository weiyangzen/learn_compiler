# Research: sources/bpf-next/tools/power/acpi/tools/acpidump/apdump.c

Source group: `group-004564-939cbf174f10`
Grouped report: `Docs/researches/groups/group-004564-939cbf174f10_research.md`

## `sources/bpf-next/tools/power/acpi/tools/acpidump/apdump.c`
Purpose: core dumping logic for ACPI tables from memory or files.

Important symbols/configuration: `ap_is_valid_header()` validates nameseg and minimum length; `ap_is_valid_checksum()` special-cases RSDP; `ap_get_table_length()` dispatches between normal tables and RSDP; `ap_dump_table_buffer()` prints summary, writes binary output, or emits `acpixtract`-compatible hex dumps with 64-bit addresses; higher-level entry points dump all tables, by address, by name, or from file.

Dependencies: `acpidump.h`, ACPICA checksum/string helpers, and OSL table lookup hooks.

Integration role: converts table blobs returned by OSL/file layers into user-visible outputs.

Risks/study notes: file-path dumping trusts `table->length` after only limited validation; `AP_MAX_ACPI_FILES` hard-stops enumeration; checksum failures are warnings, not fatal.
