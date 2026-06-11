# Research: sources/bpf-next/drivers/i2c/i2c-core-base.c

Source group: `group-001917-917248caca0d`
Grouped report: `Docs/researches/groups/group-001917-917248caca0d_research.md`

## `sources/bpf-next/drivers/i2c/i2c-core-base.c`
- Purpose: main I2C core implementation for bus registration, client lifecycle, probing/matching, transfer entry points, recovery, sysfs instantiation, host-notify IRQ mapping, and adapter/driver enumeration.
- Important symbols: `i2c_bus_type`, `i2c_client_type`, `i2c_adapter_type`; client creation/removal via `i2c_new_client_device()` and `i2c_unregister_device()`; adapter lifecycle via `i2c_add_adapter()`, `i2c_add_numbered_adapter()`, `i2c_del_adapter()`; transfer path `__i2c_transfer()`/`i2c_transfer()`; quirk gate `i2c_check_for_quirks()`; recovery path `i2c_init_recovery()`/`i2c_generic_scl_recovery()`.
- Configuration/data flow: address encoding uses `I2C_ADDR_OFFSET_TEN_BIT` and `I2C_ADDR_OFFSET_SLAVE`; matching order is OF, then ACPI, then `id_table`; sysfs `new_device`/`delete_device` accept encoded addresses and track userspace-created clients in `userspace_clients`; firmware timing defaults come from `i2c_parse_fw_timings()`.
- Dependencies: Linux device core, runtime PM, ACPI/OF helpers, GPIO/pinctrl for recovery, IRQ domains for SMBus Host Notify, debugfs, tracepoints, and helpers declared in `i2c-core.h`.
- Integration role: this is the hub every adapter and client driver depends on; mux children, SMBus emulation, `/dev/i2c-*`, slave helpers, OF population, and alert/host-notify plumbing all terminate here.
- Risks: heavy lifetime/locking complexity around `core_lock`, `bus_lock`, mux recursion, IDR removal, and delayed `device_unregister()` completion; subtle error unwinding in probe/recovery/client registration; address-busy checks must stay consistent across mux parent/child traversal.
- Study notes: trace the normal path `i2c_add_adapter()` -> `i2c_register_adapter()` -> firmware/device registration -> driver probing, then separately trace `i2c_new_client_device()` and `i2c_transfer()` to understand the core object and I/O model.
