# Research: sources/bpf-next/drivers/acpi/acpica/nsrepair.c

Source group: `group-001025-d35f2e78bb87`
Grouped report: `Docs/researches/groups/group-001025-d35f2e78bb87_research.md`

## `sources/bpf-next/drivers/acpi/acpica/nsrepair.c`
- Purpose: repairs common firmware return-value mistakes for predefined names and package elements.
- Important symbols: `acpi_ns_simple_repair`, `acpi_ns_repair_null_element`, `acpi_ns_remove_null_elements`, `acpi_ns_wrap_with_package`; static repair table `acpi_object_repair_info`.
- Dependencies: conversion helpers in `nsconvert.c`, predefined-name matching, object constructors, repair flags such as `ACPI_OBJECT_REPAIRED` and `ACPI_OBJECT_WRAPPED`.
- Integration role: adaptive compatibility layer invoked from predefined return checking before final failure.
- Risks: repair logic deliberately changes returned object identity and type; some repairs are name-specific (`_CRS`, `_DMA`, `_PRS`, `_DEP`, `_MLS`, `_STR`), others are generic based on expected type bitmaps.
- Study notes: missing required package elements can be synthesized as zero integer, empty string, or empty buffer; wrapping is used for BIOSes that return one object where a variable-length package-of-objects was required; removed NULLs only apply to selected variable package classes.
