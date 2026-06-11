# Research: sources/bpf-next/drivers/acpi/processor_pdc.c

Source group: `group-001035-a7bb044cdb0c`
Grouped report: `Docs/researches/groups/group-001035-a7bb044cdb0c_research.md`

## `sources/bpf-next/drivers/acpi/processor_pdc.c`
- Purpose: builds and evaluates `_PDC` capability buffers for processor objects as part of firmware/OS capability handshake.
- Important symbols: `acpi_set_pdc_bits()` fills the three-word buffer; `acpi_processor_set_pdc()` allocates/evaluates/frees one `_PDC` object list; `acpi_early_processor_set_pdc()` walks processor namespace objects early in boot.
- Dependencies: ACPICA namespace walking, processor presence checks, and arch hooks `arch_has_acpi_pdc()` / `arch_acpi_set_proc_cap_bits()`.
- Integration role: early-boot firmware negotiation path for newer processor features before full processor-driver startup.
- Risks: capability payload is fixed at 12 bytes and entirely arch-driven; failures to evaluate `_PDC` only downgrade behavior and mostly log at debug level.
- Study notes: both `Processor` namespace objects and `ACPI_PROCESSOR_DEVICE_HID` devices are covered, and absent processors are skipped via `processor_physically_present()`.
