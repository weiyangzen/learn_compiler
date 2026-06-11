# Research: sources/bpf-next/drivers/acpi/acpica/utcopy.c

Source group: `group-001028-114aa2b6af00`
Grouped report: `Docs/researches/groups/group-001028-114aa2b6af00_research.md`

## `sources/bpf-next/drivers/acpi/acpica/utcopy.c`
Purpose: translate between internal ACPICA operand/package objects and external API `union acpi_object` representations, and clone internal objects/packages. Key symbols: `acpi_ut_copy_iobject_to_eobject`, `acpi_ut_copy_eobject_to_iobject`, `acpi_ut_copy_iobject_to_iobject`, plus many static helpers for simple/package recursion. Dependencies: operand/object constructors, package-tree walker, namespace type helpers, OS mutex/semaphore creation for copied sync objects, reference-count helpers. Integration role: serialization/deserialization boundary for public APIs and internal duplication logic. Risks/study notes: package handling is recursive on external-to-internal conversion but iterative via package walker elsewhere; only a narrow subset of external object/reference types is supported; cloned mutex/event objects get fresh OS primitives rather than copied handles.
