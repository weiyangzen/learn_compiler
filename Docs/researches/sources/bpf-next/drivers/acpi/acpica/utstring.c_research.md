# Research: sources/bpf-next/drivers/acpi/acpica/utstring.c

Source group: `group-001029-540ac749b7ac`
Grouped report: `Docs/researches/groups/group-001029-540ac749b7ac_research.md`

## `sources/bpf-next/drivers/acpi/acpica/utstring.c`
Purpose: ACPICA string-display and ACPI-name sanitation helpers.

Important symbols/configuration: `acpi_ut_print_string` emits escaped ASCII for debug output; `acpi_ut_repair_name` replaces invalid ACPI name characters with `_`; tool-only `ut_convert_backslashes` normalizes path separators.

Dependencies/integration: uses `acpi_os_printf`, `acpi_ut_valid_name_char`, namespace constants like `ACPI_ROOT_PATHNAME`, and slack-policy global `acpi_gbl_enable_interpreter_slack`. Name repair feeds namespace robustness when firmware contains invalid names.

Risks: repaired names deliberately mutate the buffer in place, so callers must not pass const storage. Name repair changes observable namespace spellings, which may complicate correlating bad firmware names with logs.

Study notes: the comment says “change invalid characters to `*`” but implementation uses `_`; the code is authoritative. `acpi_ut_print_string` truncates with `...` when `max_length` is hit.
