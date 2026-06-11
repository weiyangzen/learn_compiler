# Research: sources/bpf-next/include/linux/i2c.h

Source group: `group-003762-005a6a124636`
Grouped report: `Docs/researches/groups/group-003762-005a6a124636_research.md`

## `sources/bpf-next/include/linux/i2c.h`
Purpose: central kernel I2C API defining clients, adapters, drivers, algorithms, transfers, SMBus helpers, locking, quirks, recovery, firmware/ACPI integration, and registration APIs. Important symbols: `struct i2c_client`, `i2c_driver`, `i2c_adapter`, `i2c_algorithm`, `i2c_bus_recovery_info`, `i2c_adapter_quirks`, master/SMBus transfer helpers, device creation APIs, lock helpers, bus suspend markers, and firmware discovery helpers (`of_*`, `i2c_acpi_*`). Dependencies/integration: this is the subsystem spine connecting the driver model, OF/ACPI, GPIO/pinctrl recovery, regulators, IRQ domains, SMBus emulation, mux trees, and userspace-instantiated devices. Risks/study notes: numerous APIs are conditionally stubbed when `CONFIG_I2C` or related options are off; adapter quirks and lock semantics are critical for safe combined transfers and mux topologies; driver detection callbacks operate on a partially initialized pseudo-client and have stricter rules than normal probe paths.
