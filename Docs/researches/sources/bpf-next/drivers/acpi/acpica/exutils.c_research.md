# Research: sources/bpf-next/drivers/acpi/acpica/exutils.c

Source group: `group-001024-cc18feaa9766`
Grouped report: `Docs/researches/groups/group-001024-cc18feaa9766_research.md`

## `sources/bpf-next/drivers/acpi/acpica/exutils.c`
- Purpose: miscellaneous executor utilities: interpreter lock entry/exit, global lock helpers, integer truncation for 32-bit tables, numeric/string ID formatting, and opregion space-ID validation.
- Important symbols/config: `DEFINE_AML_GLOBALS` causes AML globals to be defined here; `acpi_ex_truncate_for32bit_table` depends on `acpi_gbl_integer_byte_width`; conversion helpers produce EISA ID, decimal integer, and PCI class strings.
- Dependencies/integration: lock helpers wrap `ACPI_MTX_INTERPRETER` and `ACPI_MTX_NAMESPACE`; global-lock helpers call mutex-object helpers tied to `acpi_gbl_global_lock_mutex`.
- Risks/study notes: `acpi_ex_enter_interpreter`/`exit_interpreter` log failures but do not propagate them, so callers assume lock operations are fatal/non-recoverable. `acpi_is_valid_space_id` explicitly whitelists `DATA_TABLE` and `FIXED_HARDWARE` above the predefined range.
