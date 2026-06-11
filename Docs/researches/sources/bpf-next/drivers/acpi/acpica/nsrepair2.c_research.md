# Research: sources/bpf-next/drivers/acpi/acpica/nsrepair2.c

Source group: `group-001026-4b39f553a345`
Grouped report: `Docs/researches/groups/group-001026-4b39f553a345_research.md`

## `sources/bpf-next/drivers/acpi/acpica/nsrepair2.c`
- Purpose: per-predefined-name return-object repair layer for ACPICA namespace evaluation. `acpi_ns_complex_repairs()` dispatches to name-specific fixups after earlier validation fails or needs normalization.
- Important symbols: `acpi_repair_info`, `acpi_ns_repairable_names[]`, repair handlers for `_ALR/_CID/_CST/_FDE/_GTM/_HID/_PRT/_PSS/_TSS`, generic helpers `acpi_ns_check_sorted_list()`, `acpi_ns_sort_list()`, `acpi_ns_remove_element()`. `ACPI_FDE_*` constants define the byte-to-DWORD buffer expansion contract.
- Dependencies/integration: consumes `struct acpi_evaluate_info`, `struct acpi_namespace_node`, and `union acpi_operand_object`; uses namespace lookup (`acpi_ns_get_node`), object constructors/destructors (`acpi_ut_create_*`, `acpi_ut_remove_reference`), and ACPICA warning/debug macros. This sits between method evaluation and higher-level consumers, repairing firmware quirks without changing callers.
- Risks: heavy reliance on exact package layouts and integer positions; malformed packages can return operand/package-limit errors. `_CID` package repair preserves original element refcount manually, and `_CST` element removal adjusts package count in-place, so ownership assumptions are delicate. `_PRT` swaps fields purely by type check on element 3, which is intentionally heuristic.
- Study notes: this file encodes firmware-compat policy more than generic validation. The core pattern is “validate sorted/package shape, mutate returned object, set `ACPI_OBJECT_REPAIRED`”.
