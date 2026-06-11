# Research: sources/bpf-next/drivers/acpi/acpica/dsobject.c

Source group: `group-001021-818ad422316b`
Grouped report: `Docs/researches/groups/group-001021-818ad422316b_research.md`

## `sources/bpf-next/drivers/acpi/acpica/dsobject.c`
- Purpose: conversion between parse objects and compact internal operand objects, plus namespace-node attachment for named objects.
- Important symbols: `acpi_ds_build_internal_object`, `acpi_ds_build_internal_buffer_obj`, `acpi_ds_create_node`, `acpi_ds_init_object_from_op`.
- Dependencies/integration: relies on opcode metadata (`acpi_ps_get_opcode_info`), namespace lookup, method-data pseudo-nodes, and object constructors. Package/namepath handling preserves unresolved references for later fixup rather than forcing immediate resolution.
- Risks/study notes: package elements intentionally allow unresolved namepaths by storing scope and AML pointers; string objects point into ACPI table memory and are flagged `AOPOBJ_STATIC_POINTER`; buffer/package initialization depends on caller-populated walk-state operands for namespace-node backpointers.
