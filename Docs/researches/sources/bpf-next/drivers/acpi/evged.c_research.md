# Research: sources/bpf-next/drivers/acpi/evged.c

Source group: `group-001032-fa1be9d0d688`
Grouped report: `Docs/researches/groups/group-001032-fa1be9d0d688_research.md`

## `sources/bpf-next/drivers/acpi/evged.c`
- Purpose: driver for ACPI Generic Event Devices (`ACPI0013`) that map interrupts from `_CRS` to AML event methods.
- Important symbols/config: `struct acpi_ged_device`, `struct acpi_ged_event`; IRQ handler executes `_EVT` or per-GSI `_Exx`/`_Lxx` method chosen from GSI and trigger polarity.
- Dependencies: ACPI resource walking, IRQ request/free, platform driver core.
- Integration role: lets firmware express interrupt-driven platform events entirely in ACPI namespace without bespoke kernel glue.
- Risks: `_CRS` parsing assumes interrupt resources are valid and one interrupt per resource is meaningful; AML execution happens in threaded IRQ context, so buggy firmware can make interrupt handling slow or noisy.
- Study notes: key control flow is `_CRS` walk -> `acpi_ged_request_interrupt()` -> request threaded IRQ -> `acpi_ged_irq_handler()` -> `acpi_execute_simple_method()`.
