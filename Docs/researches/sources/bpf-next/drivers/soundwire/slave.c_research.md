# Research: sources/bpf-next/drivers/soundwire/slave.c

Source group: `group-003298-371fe6ed51af`
Grouped report: `Docs/researches/groups/group-003298-371fe6ed51af_research.md`

## `sources/bpf-next/drivers/soundwire/slave.c`
- Purpose: SoundWire slave device creation and firmware discovery via ACPI or DT.
- Important symbols/config:
  - `sdw_slave_add()` allocates/registers `struct sdw_slave`, sets device naming from controller/link/manufacturer/part/class/unique IDs, initializes completions/locks, and calls SDCA discovery before `device_register()`.
  - ACPI discovery: `sdw_acpi_find_slaves()` plus duplicate checking that may ignore unique IDs if firmware provides only duplicate-compatible devices.
  - DT discovery: `sdw_of_find_slaves()` parses `compatible` and `reg` pairs into `sdw_slave_id`.
- Dependencies/integration:
  - Used by bus enumeration flows after the master device exists.
  - Integrates with SDCA helpers and slave debugfs/sysfs.
- Risks:
  - ACPI duplicate handling is O(N²) and intentionally brute-force.
  - Device naming and matching semantics depend on whether unique IDs are trustworthy.
  - `sdw_slave_add()` inserts into `bus->slaves` before device registration; unwind must stay consistent.
- Study notes: this file is about Linux device instantiation, not bus traffic. It defines how discovered peripherals become `struct device`s.
