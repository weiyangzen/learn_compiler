# Research: sources/bpf-next/drivers/acpi/acpica/exconcat.c

Source group: `group-001023-765ece4f95e4`
Grouped report: `Docs/researches/groups/group-001023-765ece4f95e4_research.md`

## `sources/bpf-next/drivers/acpi/acpica/exconcat.c`
- Purpose: executor support for AML concatenation operators over integers, strings, buffers, and ACPICA’s non-spec extension for arbitrary object types.
- Important symbols: `acpi_ex_do_concatenate()` normalizes operand types, converts operand1 to match operand0’s type, then emits either a buffer (int+int or buf+buf) or string; `acpi_ex_convert_to_object_type_string()` implements the extension by converting unsupported object types to strings like `"[Type Object]"`; `acpi_ex_concat_template()` concatenates two resource templates by stripping each end tag and writing one new `aml_resource_end_tag`.
- Dependencies: conversion helpers from `acinterp`, resource-template helper `acpi_ut_get_resource_end_tag`, integer width globals.
- Integration role: runtime implementation for AML `Concatenate`/resource-template operations used by the interpreter.
- Risks: implicit conversion semantics are driven entirely by operand0 type; integer concatenation is little-endian raw-byte concatenation; string concatenation relies on previously converted null-terminated strings.
- Study notes: this is a good example of ACPICA extending AML behavior for debug/usability while keeping the spec behavior for standard types.
