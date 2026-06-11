# Research: sources/bpf-next/drivers/pnp/pnpacpi/rsparser.c

Source group: `group-003098-0dba151fa47d`
Grouped report: `Docs/researches/groups/group-003098-0dba151fa47d_research.md`

## `sources/bpf-next/drivers/pnp/pnpacpi/rsparser.c`
Purpose: translates ACPI resource descriptors into PnP resource/option lists and encodes chosen PnP resources back into ACPI `_SRS` templates. Important symbols: `pnpacpi_allocated_resource()`, `pnpacpi_parse_resource_option_data()`, `pnpacpi_build_resource_template()`, and the per-type encode helpers for IRQ/DMA/IO/memory; it also special-cases HP vendor CCSR descriptors and GPIO interrupt resources. Dependencies/integration: depends on ACPI helper APIs, `pcibios_penalize_isa_irq()`, and the PnP add/register helpers. Risks/study notes: if a `_CRS` interrupt descriptor contains multiple interrupts, the file clears `PNP_WRITE` because the encoder only supports one interrupt per descriptor; parse coverage is broader than encode coverage.
