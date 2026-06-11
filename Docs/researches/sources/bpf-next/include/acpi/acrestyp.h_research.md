# Research: sources/bpf-next/include/acpi/acrestyp.h

Source group: `group-003710-1837573422a2`
Grouped report: `Docs/researches/groups/group-003710-1837573422a2_research.md`

## `sources/bpf-next/include/acpi/acrestyp.h`
- Purpose: typed representation of ACPI resource descriptors (`_CRS`, `_PRS`, etc.), plus the constants used to interpret descriptor attributes.
- Important symbols: attribute enums/macros for memory/IO/IRQ/DMA semantics; packed structs for every descriptor family (`acpi_resource_irq`, `dma`, `io`, `memory32`, `address16/32/64`, `gpio`, `i2c/spi/uart/csi2`, pin/group/clock resources); master `union acpi_resource_data` and `struct acpi_resource`; walker helpers `ACPI_RS_SIZE`, `ACPI_NEXT_RESOURCE`.
- Dependencies/integration: relies on ACPICA base macros like `ACPI_FLEX_ARRAY`, `ACPI_UUID_LENGTH`, `ACPI_ROUND_UP_TO_NATIVE_WORD`; this is the data model consumed by public resource APIs declared in `acpixf.h`.
- Risks/study notes: structure packing is explicit and critical for firmware ABI compatibility; several descriptors contain trailing flexible arrays or external pointer fields, so the in-memory parsed form differs from raw AML bytes; there is a duplicated macro name `ACPI_PIN_CONFIG_DEFAULT` for different semantic groups, worth noting when grepping.
