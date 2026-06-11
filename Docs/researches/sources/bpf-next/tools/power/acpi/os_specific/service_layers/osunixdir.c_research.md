# Research: sources/bpf-next/tools/power/acpi/os_specific/service_layers/osunixdir.c

Source group: `group-004564-939cbf174f10`
Grouped report: `Docs/researches/groups/group-004564-939cbf174f10_research.md`

## `sources/bpf-next/tools/power/acpi/os_specific/service_layers/osunixdir.c`
Purpose: Unix directory traversal adapter for ACPICA tools.

Important symbols/configuration: `external_find_info` stores directory stream, wildcard, requested type, and a reusable `temp_buffer`; exported APIs are `acpi_os_open_directory()`, `acpi_os_get_next_filename()`, and `acpi_os_close_directory()`.

Dependencies: `dirent.h`, `fnmatch.h`, `stat(2)`, and ACPICA’s `REQUEST_FILE_ONLY` / `REQUEST_DIR_ONLY` conventions.

Integration role: used by `oslinuxtbl.c` to enumerate sysfs/custom ACPI table files.

Risks/study notes: returned filename pointer aliases an internal temp buffer and is invalidated by the next call; the code allocates/free a path string per entry; comments claiming `dir_entry` is “on the stack” are inaccurate but harmless; `dir_pathname` is borrowed, not copied.
