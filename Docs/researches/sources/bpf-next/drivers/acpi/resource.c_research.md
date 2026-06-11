# Research: sources/bpf-next/drivers/acpi/resource.c

Source group: `group-001035-a7bb044cdb0c`
Grouped report: `Docs/researches/groups/group-001035-a7bb044cdb0c_research.md`

## `sources/bpf-next/drivers/acpi/resource.c`
- Purpose: converts ACPI resource descriptors (`_CRS`, `_DMA`) into Linux `struct resource` / `resource_entry` objects and provides IRQ/resource helper APIs.
- Important symbols: `acpi_dev_resource_memory()`, `acpi_dev_resource_io()`, `acpi_dev_resource_address_space()`, `acpi_dev_resource_interrupt()`, `acpi_dev_get_resources()`, `acpi_dev_get_dma_resources()`, `acpi_resource_consumer()`.
- Dependencies: ACPICA resource walkers/converters, Linux resource/IRQ registration, DMI quirk tables, and optional x86 IRQ override behavior.
- Integration role: shared ACPI resource-decoding layer used broadly by bus and device drivers to interpret firmware resource assignments.
- Risks: `acpi_dev_resource_len_valid()` intentionally does not require `reslen == len` because firmware often lies, so malformed-but-nonempty descriptors may still pass; IRQ override behavior is highly platform- and DMI-dependent and can materially change interrupt polarity/trigger mode.
- Study notes: extended IRQ descriptors are treated differently from legacy IRQ descriptors for override purposes; producer/consumer and translation-offset semantics are preserved in address-space windows through `resource_win.offset`.
