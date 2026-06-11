# Research: sources/bpf-next/drivers/acpi/acpica/evxfevnt.c

Source group: `group-001023-765ece4f95e4`
Grouped report: `Docs/researches/groups/group-001023-765ece4f95e4_research.md`

## `sources/bpf-next/drivers/acpi/acpica/evxfevnt.c`
- Purpose: exported fixed-event and ACPI mode control APIs for non-reduced-hardware systems.
- Important symbols/configuration: `acpi_enable()` transitions from legacy to ACPI mode via `acpi_hw_set_mode()` and polls up to 30,000 times with `acpi_os_stall(100)`; `acpi_disable()` transitions back; `acpi_enable_event()`, `acpi_disable_event()`, and `acpi_clear_event()` manipulate fixed-event enable/status bit registers via `acpi_write_bit_register`; `acpi_get_event_status()` synthesizes `ACPI_EVENT_FLAG_*` bits from handler presence and hardware bits.
- Dependencies: FADT presence (`acpi_gbl_fadt_index`), reduced-hardware flag, low-level hardware helpers (`acpi_hw_get_mode`, `acpi_read/write_bit_register`), fixed-event metadata arrays.
- Integration role: public mode/event control layer used by higher-level handler registration code and OS power/event management.
- Risks: hardware response is verified by rereading enable bits and by mode polling, so failures may be platform-specific and timing-sensitive; `flags` arguments are reserved and unused in enable/disable paths.
- Study notes: fixed events are modeled as simple register bits plus an installed handler slot; compare with GPE APIs in `evxfgpe.c`, which are more stateful and reference-counted.
