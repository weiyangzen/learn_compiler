# Research: sources/bpf-next/drivers/acpi/acpica/amlresrc.h

Source group: `group-001020-30c73c2c3035`
Grouped report: `Docs/researches/groups/group-001020-30c73c2c3035_research.md`

## `sources/bpf-next/drivers/acpi/acpica/amlresrc.h`
- Purpose: defines AML resource descriptor tags and packed C overlays for raw AML resource templates.
- Important symbols: resource tag name macros (`ACPI_RESTAG_*`), default small descriptor sizes, packed small/large descriptor structs (`aml_resource_irq`, `aml_resource_address64`, `aml_resource_gpio`, serial bus descriptors, pin/clock descriptors), and `union aml_resource`.
- Integration role: foundational ABI/layout header for resource parsing and generation; `acresrc.h` conversion code uses these structs as exact byte overlays on AML buffers.
- Dependencies: uses `#pragma pack(1)`, ACPICA integer types, `ACPI_FLEX_ARRAY`, and parser/node types for helper interfaces like `mp_save_gpio_info`.
- Risks/study notes: many descriptors have optional trailing payloads indicated only by offsets/lengths in the fixed header. Revision constants (`AML_RESOURCE_*_REVISION`) matter because consumers must interpret the same binary layout differently across ACPI versions.
