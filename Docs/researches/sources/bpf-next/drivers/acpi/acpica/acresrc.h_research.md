# Research: sources/bpf-next/drivers/acpi/acpica/acresrc.h

Source group: `group-001020-30c73c2c3035`
Grouped report: `Docs/researches/groups/group-001020-30c73c2c3035_research.md`

## `sources/bpf-next/drivers/acpi/acpica/acresrc.h`
- Purpose: central interface for ACPICA resource-manager code that converts between raw AML resource descriptors and internal `struct acpi_resource` forms, plus debug dump support.
- Important symbols: packed descriptor-table entry types `struct acpi_rsconvert_info` and `struct acpi_rsdump_info`; conversion opcode enums `ACPI_RSCONVERT_OPCODES` and `ACPI_RSDUMP_OPCODES`; helper macros `ACPI_RSC_TABLE_SIZE`, `ACPI_RS_OFFSET`, `AML_OFFSET`.
- Configuration/integration: includes `amlresrc.h`, conditionally packs structs with `#pragma pack(1)`, and exposes dispatch tables such as `acpi_gbl_set_resource_dispatch[]`, `acpi_gbl_get_resource_dispatch[]`, dump tables, and per-resource conversion arrays (`acpi_rs_convert_gpio[]`, `acpi_rs_get_irq[]`, etc.).
- Dependencies: tightly coupled to AML descriptor layouts (`union aml_resource`), ACPICA namespace/evaluation objects, and debugger-only dump code under `ACPI_DEBUGGER` / `ACPI_DEBUG_OUTPUT`.
- Risks/study notes: conversion correctness depends on exact offsets and opcode-table interpretation. The conditional packing note matters because these structs are metadata, not performance-critical data paths; misalignment or compiler packed-pointer limitations can silently break table-driven conversions.
