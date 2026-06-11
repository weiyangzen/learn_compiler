# Research: sources/bpf-next/drivers/acpi/acpica/nsnames.c

Source group: `group-001025-d35f2e78bb87`
Grouped report: `Docs/researches/groups/group-001025-d35f2e78bb87_research.md`

## `sources/bpf-next/drivers/acpi/acpica/nsnames.c`
- Purpose: builds, formats, and normalizes namespace pathnames.
- Important symbols: `acpi_ns_get_external_pathname`, `acpi_ns_get_pathname_length`, `acpi_ns_handle_to_name`, `acpi_ns_handle_to_pathname`, `acpi_ns_build_normalized_path`, `acpi_ns_get_normalized_pathname`, `acpi_ns_build_prefixed_pathname`, `acpi_ns_normalize_pathname`.
- Dependencies: handle validation, buffer initialization, name externalization, normalized-path builder, root node globals.
- Integration role: shared pathname utility layer for diagnostics, namespace resolution messages, and public handle-to-name/path APIs.
- Risks: `acpi_ns_build_normalized_path` uses AML-style root and separator conventions internally; callers must size buffers correctly; normalization strips trailing underscores aggressively per nameseg.
- Study notes: path builder constructs the name in reverse while walking parents, then reverses the buffer; `no_trailing` removes padding underscores from each segment for prettier external names.
