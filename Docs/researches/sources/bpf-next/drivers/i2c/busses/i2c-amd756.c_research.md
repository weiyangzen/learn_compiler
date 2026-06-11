# Research: sources/bpf-next/drivers/i2c/busses/i2c-amd756.c

Source group: `group-001906-1e1ab6e3a03c`
Grouped report: `Docs/researches/groups/group-001906-1e1ab6e3a03c_research.md`

## `sources/bpf-next/drivers/i2c/busses/i2c-amd756.c`
Purpose: SMBus host driver for AMD756/766/768/8111-first-interface and NVIDIA nForce variants. It uses global enable/status registers, port-based polling, and a singleton adapter.

Important symbols: `amd756_transaction()`, `amd756_access()`, chip ID table with `driver_data`, and shared global `amd756_ioport`. Dependencies: PCI probing, ACPI region conflict checks, port I/O, SMBus emulation via `smbus_xfer`. Integration role: legacy PCI SMBus support covering several closely related chipsets from one codepath. Risks/study notes: only one device is supported; function-number checks differentiate AMD vs nForce probing; timeout recovery sends an abort and returns `-EIO`, so callers lose finer-grained failure cause after abort.
