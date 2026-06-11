# Research: sources/bpf-next/drivers/acpi/acpica/rsmemory.c

Source group: `group-001027-6375e2bfe359`
Grouped report: `Docs/researches/groups/group-001027-6375e2bfe359_research.md`

## `sources/bpf-next/drivers/acpi/acpica/rsmemory.c`
Purpose: conversion tables for memory descriptors and vendor-defined resources.

Important symbols/configuration:
- `acpi_rs_convert_memory24`, `acpi_rs_convert_memory32`, `acpi_rs_convert_fixed_memory32`.
- `acpi_rs_get_vendor_small`, `acpi_rs_get_vendor_large`, `acpi_rs_set_vendor`.

Dependencies:
- Uses generic converter engine in `rsmisc.c`.
- Vendor sizing policy is mirrored in `rscalc.c` and dispatch in `rsinfo.c`.

Integration role:
- Covers classic memory ranges plus vendor payload descriptors that carry arbitrary bytes and later support UUID-based querying in `rsxface.c`.

Risks:
- Vendor descriptor emission switches small vs large form solely on `byte_length > 7`; all code using vendor resources must preserve length accurately.
- Vendor payload is opaque here; no schema validation beyond byte count.

Study notes:
- Vendor get-converters differ only by AML header size; data handling is otherwise identical.
- Memory descriptors are some of the simplest examples of a flag bit plus contiguous numeric range fields.
