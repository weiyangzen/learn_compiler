# Research: sources/bpf-next/drivers/acpi/acpica/nsxfeval.c

Source group: `group-001026-4b39f553a345`
Grouped report: `Docs/researches/groups/group-001026-4b39f553a345_research.md`

## `sources/bpf-next/drivers/acpi/acpica/nsxfeval.c`
- Purpose: public ACPI object evaluation interfaces. Converts external params to internal objects, evaluates namespace targets, converts internal return objects back to external `union acpi_object`.
- Important symbols: `acpi_evaluate_object_typed()`, `acpi_evaluate_object()`, private `acpi_ns_resolve_references()`. Exported symbols: `acpi_evaluate_object_typed`, `acpi_evaluate_object`, `acpi_walk_namespace`, `acpi_get_devices`, data attach/detach/get APIs.
- Dependencies/integration: bridges public handles/pathnames into `acpi_ns_evaluate()`, uses object copy helpers (`acpi_ut_copy_eobject_to_iobject`, `acpi_ut_copy_iobject_to_eobject`), buffer sizing/initialization helpers, and interpreter enter/exit for return-object cleanup. Device enumeration uses `_HID/_CID/_STA` helpers and the internal namespace walker.
- Risks: typed evaluation frees caller-allocated return storage only for the `ACPI_ALLOCATE_BUFFER` case on type mismatch. `acpi_ns_resolve_references()` only dereferences top-level `Index`/`RefOf` return objects, not nested package references. `acpi_get_devices()` prunes subtrees on `_STA` failures/non-present states, which affects discovery breadth.
- Study notes: this file is the main public API façade over namespace evaluation and walking. The device callback shows ACPICA’s policy of deferring `_STA` until HID/CID match when a specific HID filter is requested.
