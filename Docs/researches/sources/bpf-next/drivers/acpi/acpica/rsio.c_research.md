# Research: sources/bpf-next/drivers/acpi/acpica/rsio.c

Source group: `group-001027-6375e2bfe359`
Grouped report: `Docs/researches/groups/group-001027-6375e2bfe359_research.md`

## `sources/bpf-next/drivers/acpi/acpica/rsio.c`
Purpose: conversion tables for I/O, fixed I/O, generic register, end-dependent, end-tag, and start-dependent-function descriptors.

Important symbols/configuration:
- `acpi_rs_convert_io`, `acpi_rs_convert_fixed_io`, `acpi_rs_convert_generic_reg`.
- `acpi_rs_convert_end_dpf`, `acpi_rs_convert_end_tag`.
- `acpi_rs_get_start_dpf`, `acpi_rs_set_start_dpf`: asymmetric handling for optional priority flag byte.

Dependencies:
- Executed by generic conversion engine in `rsmisc.c`.
- Resource type IDs/AML names wired through `rsinfo.c`.

Integration role:
- Handles several foundational small/large resource forms plus the descriptor terminators used by list walkers.

Risks:
- Start-dependent-function conversion has optimization paths for omitting the flag byte; correctness depends on descriptor length and default priority semantics matching spec expectations.
- End-tag setup hardcodes checksum behavior to zero on output.

Study notes:
- `INITGET`/`INITSET` plus `EXIT_EQ/EXIT_NE` opcodes show how control flow is embedded in conversion tables, not handwritten per descriptor.
- Generic register conversion is straightforward and a good starting example of the table format.
