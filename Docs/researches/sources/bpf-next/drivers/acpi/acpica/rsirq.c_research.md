# Research: sources/bpf-next/drivers/acpi/acpica/rsirq.c

Source group: `group-001027-6375e2bfe359`
Grouped report: `Docs/researches/groups/group-001027-6375e2bfe359_research.md`

## `sources/bpf-next/drivers/acpi/acpica/rsirq.c`
Purpose: conversion tables for IRQ, extended IRQ, DMA, and fixed DMA descriptors.

Important symbols/configuration:
- `acpi_rs_get_irq`, `acpi_rs_set_irq`: classic IRQ descriptor handling, including optional flags-byte optimization.
- `acpi_rs_convert_ext_irq`: extended IRQ with interrupt count/table and optional resource source.
- `acpi_rs_convert_dma`, `acpi_rs_convert_fixed_dma`.

Dependencies:
- Bitmask encode/decode helpers from `rsutils.c`.
- Generic conversion interpreter from `rsmisc.c`.

Integration role:
- Translates compact AML IRQ/DMA encodings into explicit interrupt/channel arrays in internal resource structures.

Risks:
- IRQ and DMA correctness relies on bitmask conversion; out-of-range list values are not visibly checked here before encoding.
- Extended IRQ sizing assumes at least one interrupt in tables elsewhere; validation is mostly external/commented in `rsmisc.c`.
- Descriptor-length optimization may emit shorter AML forms only when flags match default spec values.

Study notes:
- Compare `BITMASK16` vs `COUNT`/`MOVE32`: classic IRQ uses compressed mask encoding, extended IRQ stores full `u32` interrupt entries.
- Commented-out historical validation in `rsmisc.c` hints these descriptors are spec-sensitive.
