# Research: sources/bpf-next/drivers/acpi/acpica/exconvrt.c

Source group: `group-001023-765ece4f95e4`
Grouped report: `Docs/researches/groups/group-001023-765ece4f95e4_research.md`

## `sources/bpf-next/drivers/acpi/acpica/exconvrt.c`
- Purpose: core object conversion routines used by the AML executor for implicit/explicit coercions.
- Important symbols: `acpi_ex_convert_to_integer()` accepts integer/buffer/string and uses explicit vs implicit string parsing rules; `acpi_ex_convert_to_buffer()` converts integers to raw little-endian bytes and strings to buffers including a null terminator; `acpi_ex_convert_to_ascii()` is the integer-to-decimal/hex formatter with optional leading-zero suppression; `acpi_ex_convert_to_string()` covers integer and buffer formatting for explicit decimal/hex and implicit hex string conversions; `acpi_ex_convert_to_target_type()` applies AML store-target coercion rules based on runtime arg class and destination type.
- Dependencies: utility parsers/formatters (`acpi_ut_*`), global integer width/bit width, opcode metadata in `walk_state->op_info`.
- Integration role: shared coercion layer for arithmetic, comparison, store, and concatenation paths across the interpreter.
- Risks: conversion semantics are AML-specific, not C-like; buffers convert to integers as raw little-endian data, not parsed text; target-type conversion intentionally downgrades `AE_TYPE` to success so stores can overwrite with a new type when implicit conversion is not allowed.
- Study notes: this file is central to understanding ACPICA’s “first operand determines coercion” behavior seen elsewhere, especially in logical and concatenate operations.
