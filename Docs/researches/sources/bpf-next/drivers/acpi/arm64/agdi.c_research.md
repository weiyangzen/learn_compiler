# Research: sources/bpf-next/drivers/acpi/arm64/agdi.c

Source group: `group-001030-cec6f67874fc`
Grouped report: `Docs/researches/groups/group-001030-cec6f67874fc_research.md`

## `sources/bpf-next/drivers/acpi/arm64/agdi.c`
- Purpose: ARM64 handler for the ACPI AGDI table, supporting either SDEI-based or interrupt-based fatal diagnostic/reset signaling.
- Important symbols/configuration: `struct agdi_data`, `agdi_sdei_probe()`, `agdi_interrupt_probe()`, NMI/IRQ handlers that immediately panic, platform driver `"agdi"`, `acpi_agdi_init()`.
- Dependencies: ACPI AGDI table access, SDEI APIs, GSI registration, NMI/IRQ request helpers, platform-device registration.
- Integration role: parses the AGDI table once at init, creates a platform device carrying the signaling data, and binds it to a small platform driver that registers the actual SDEI event or interrupt.
- Risks: all handlers terminate the system via `nmi_panic()`/`panic()`. Removal paths must unwind either SDEI or IRQ/NMI registration correctly; interrupt probing first attempts NMI and falls back to normal IRQ.
- Study notes: the platform device is registered before the platform driver. If driver registration fails, the device is unregistered immediately.
