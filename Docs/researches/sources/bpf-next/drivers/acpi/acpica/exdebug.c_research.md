# Research: sources/bpf-next/drivers/acpi/acpica/exdebug.c

Source group: `group-001023-765ece4f95e4`
Grouped report: `Docs/researches/groups/group-001023-765ece4f95e4_research.md`

## `sources/bpf-next/drivers/acpi/acpica/exdebug.c`
- Purpose: runtime support for `Store(..., Debug)` output when debug-object logging is enabled.
- Important symbols/configuration: compiled out under `ACPI_NO_ERROR_MESSAGES`; `acpi_ex_do_debug_object()` prints a structured representation of operand or namespace-node objects, with optional timer prefix controlled by `acpi_gbl_display_debug_timer`; recursively handles packages and several reference classes.
- Dependencies: global debug flags (`acpi_gbl_enable_aml_debug_object`, `acpi_dbg_level`), object/type-name utilities, `acpi_os_printf`, buffer dump helpers.
- Integration role: developer diagnostics path for AML `Debug` object stores.
- Risks: output can recurse through packages/references and may be verbose; buffer dumps are capped at 256 bytes here; invalid descriptors are handled defensively rather than crashing.
- Study notes: useful for understanding ACPICA’s internal object model because it distinguishes named nodes, operand objects, and multiple reference forms.
