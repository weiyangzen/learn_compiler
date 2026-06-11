# Research: sources/bpf-next/drivers/fsi/fsi-core.c

Source group: `group-001303-67543f173c6a`
Grouped report: `Docs/researches/groups/group-001303-67543f173c6a_research.md`

## `sources/bpf-next/drivers/fsi/fsi-core.c`
- Purpose: central FSI subsystem implementation: bus type, master/slave/device discovery, access APIs, error recovery, sysfs/char-device exposure, and minor allocation.
- Important symbols: `fsi_bus_type`; exported client APIs `fsi_device_read/write/peek`, `fsi_slave_read/write`, `fsi_master_register/unregister/rescan`, `fsi_driver_register/unregister`; scan path `fsi_master_scan()` -> `fsi_slave_init()` -> `fsi_slave_scan()`. Char-device policy is intertwined with `fsi_get_new_minor()` and `CONFIG_FSI_NEW_DEV_NODE`.
- Dependencies/integration: depends on master callbacks declared in `fsi-master.h`, slave/device type definitions from other headers, OF aliasing, CRC4 validation of CFAM/config entries, and tracepoints in `trace/events/fsi.h`.
- Risks: substantial ABI and topology logic lives here. Error handling retries bus operations, can issue TERM or BREAK, and mutates link timing; failures can therefore have side effects. `fsi_slave_claim_range()` is a stub with no overlap enforcement, so multiple claimants are not actually protected.
- Study notes: this file is the subsystem heart. Two especially important themes are 23-bit addressing via slave-ID extension in `fsi_slave_calc_addr()` and the legacy/new `/dev` numbering behavior.
