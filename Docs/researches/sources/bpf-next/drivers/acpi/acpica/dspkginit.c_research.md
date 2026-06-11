# Research: sources/bpf-next/drivers/acpi/acpica/dspkginit.c

Source group: `group-001022-210ba777c43e`
Grouped report: `Docs/researches/groups/group-001022-210ba777c43e_research.md`

## `sources/bpf-next/drivers/acpi/acpica/dspkginit.c`
- Purpose: builds ACPICA internal `Package` objects from parse ops and completes or defers package-element resolution, especially for module-level AML where forward references are allowed.
- Important symbols: `acpi_ds_build_internal_package_obj`, `acpi_ds_init_package_element`, static `acpi_ds_resolve_package_element`; package state uses `AOPOBJ_DATA_VALID`, `package.elements/count`, `aml_start/aml_length`, and `reference.resolved`.
- Dependencies: creates operand objects via `acpi_ut_create_internal_object`, builds elements with `acpi_ds_build_internal_object`, resolves names through `acpi_ns_lookup` and `acpi_ex_resolve_node_to_value`, and manages lifetimes with `acpi_ut_add/remove_reference`.
- Integration role: sits between parser output and namespace/interpreter objects; it makes package contents usable by later execution, with special handling for method references, nested packages, alias targets, and spec-compatible null padding/truncation.
- Risks: package element ownership is delicate; the code manually mirrors reference counts for pre-existing packages, truncates malformed package lists without failing, and silently converts unresolved package references to `NULL` in some modes. Expression-valued package elements are explicitly unsupported and return `AE_SUPPORT`.
- Study notes: trace the two execution modes separately: non-module code resolves elements immediately; module-level code records AML location and defers resolution to support forward references after table load.
