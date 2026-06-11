# Research: sources/bpf-next/drivers/acpi/sbshc.c

Source group: `group-001036-2f8062dbe2c5`
Grouped report: `Docs/researches/groups/group-001036-2f8062dbe2c5_research.md`

## `sources/bpf-next/drivers/acpi/sbshc.c`
- Purpose: platform driver for ACPI SMBus host-controller access via the embedded controller; exposes `acpi_smbus_read()`, `acpi_smbus_write()`, and alarm callback registration for other ACPI battery/SBS code.
- Important symbols: `struct acpi_smb_hc` stores EC pointer, register window offset/query bit from `_EC`, waitqueue, mutex, callback, and completion flag; `acpi_smbus_transaction()` programs EC-backed SMBus registers and blocks up to 1s on `hc->done`; `smbus_alarm()` handles EC query notifications, distinguishes transaction completion from SBS alarm events, and dispatches async callbacks for charger/manager/battery addresses.
- Dependencies/integration: depends on `ec_read()/ec_write()`, `acpi_ec_add_query_handler()`, `acpi_evaluate_integer("_EC")`, ACPI companion matching `ACPI0001/ACPI0005`, and protocol/address constants from `sbshc.h`; exported GPL symbols make this a shared low-level service.
- Risks/study notes: most register writes ignore return values after the initial protocol read, so I/O failures can be partially silent; `done` is set only when status is `SMBUS_OK`, so timeout/error completion paths rely on firmware behavior; callback invocation is intentionally deferred with `acpi_os_execute()`, and unregister waits for pending async work with `acpi_os_wait_events_complete()`.
