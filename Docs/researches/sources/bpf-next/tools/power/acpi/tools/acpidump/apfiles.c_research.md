# Research: sources/bpf-next/tools/power/acpi/tools/acpidump/apfiles.c

Source group: `group-004564-939cbf174f10`
Grouped report: `Docs/researches/groups/group-004564-939cbf174f10_research.md`

## `sources/bpf-next/tools/power/acpi/tools/acpidump/apfiles.c`
Purpose: file I/O helpers for `acpidump` output redirection, binary table writing, and reading tables from local files.

Important symbols/configuration: `ap_open_output_file()` prompts before overwrite unless EFI builds suppress it; `ap_write_to_binary_file()` derives lowercase filenames from table signatures plus instance suffixes and `FILE_SUFFIX_BINARY_TABLE`; `ap_get_table_from_file()` loads the entire file into zeroed memory using `cm_get_file_size()`.

Dependencies: `acpidump.h`, libc stdio/stat, and `cm_get_file_size()`.

Integration role: isolates file-handling policy from the dump/OSL logic.

Risks/study notes: overwrite prompt is interactive and blocks automation; filename construction assumes 4-char signatures; full-file reads are memory-heavy; `output_filename` stores the caller’s pointer, not a copied string.
