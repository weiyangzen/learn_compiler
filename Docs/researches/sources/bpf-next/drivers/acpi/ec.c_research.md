# Research: sources/bpf-next/drivers/acpi/ec.c

Source group: `group-001032-fa1be9d0d688`
Grouped report: `Docs/researches/groups/group-001032-fa1be9d0d688_research.md`

## `sources/bpf-next/drivers/acpi/ec.c`
- Purpose: primary ACPI Embedded Controller driver. It owns EC command/data port access, query/event handling, OpRegion servicing, boot-time ECDT/DSDT discovery, runtime IRQ/GPE integration, and suspend/resume behavior.
- Important symbols/config: EC register/status bits (`ACPI_EC_FLAG_*`), command enum (`READ/WRITE/BURST/QUERY`), event clearing modes (`STATUS/QUERY/EVENT`), runtime tunables via module params (`ec_delay`, `ec_max_queries`, `ec_busy_polling`, `ec_polling_guard`, `ec_storm_threshold`, `ec_freeze_events`, `ec_no_wakeup`, `ec_event_clearing`). Core state lives in `struct acpi_ec`, `struct transaction`, `struct acpi_ec_query_handler`, `struct acpi_ec_query`.
- Dependencies: ACPICA APIs for GPEs, OpRegions, `_REG`, `_Qxx`, `_GPE`, `_GLK`, ECDT; low-level port I/O (`inb/outb`); workqueues; DMI quirks; PM hooks; Linux IRQ and platform driver infrastructure. Shared EC types/functions are declared in `internal.h`.
- Integration role: provides exported legacy helpers (`ec_read`, `ec_write`, `ec_transaction`, `ec_get_handle`) and registers the ACPI EC address-space handler so AML OpRegions can transact through this driver. `first_ec` becomes the global EC instance used by other ACPI code and `ec_sys.c`.
- Risks: highly stateful concurrency between IRQ/GPE path, polling path, workqueues, and suspend/resume. Reference-counted flushing/start-stop logic is subtle. Event-clearing timing is firmware-dependent and explicitly quirked. Burst/global-lock usage and manual GPE masking can hide platform bugs or deadlock if sequencing changes.
- Study notes: trace the lifecycle in this order: ECDT/DSDT probe -> `acpi_ec_setup()` -> handler install -> transaction flow (`acpi_ec_transaction*` -> `ec_poll` -> `advance_transaction`) -> query submission (`acpi_ec_submit_query`) -> suspend/resume hooks and DMI quirk paths.
