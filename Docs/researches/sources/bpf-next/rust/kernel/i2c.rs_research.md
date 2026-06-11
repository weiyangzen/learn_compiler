# Research: sources/bpf-next/rust/kernel/i2c.rs

Source group: `group-004164-dae210929a1a`
Grouped report: `Docs/researches/groups/group-004164-dae210929a1a_research.md`

## `sources/bpf-next/rust/kernel/i2c.rs`
- Purpose: full Rust I2C subsystem layer covering device IDs, driver registration, adapters/clients, and manual client creation.
- Important symbols: `DeviceId`, `IdTable`, `i2c_device_table!`; `Adapter<T>` implementing driver registration ops; `Driver` trait; `I2cAdapter`, `I2cBoardInfo`, `I2cClient`, `Registration`, `module_i2c_driver!`.
- Dependencies/integration: integrates with generic driver/device/of/acpi/devres infrastructure and raw I2C C APIs such as `i2c_register_driver`, `i2c_match_id`, `i2c_get_adapter`, `i2c_new_client_device`.
- Risks/study notes: driver registration requires at least one ID table at build time; probe/remove/shutdown rely on `drvdata` conventions and typed pin-init ownership; `TryFrom<&Device> for &I2cClient` depends on runtime type verification; manual client registration uses `from_err_ptr` and returns `ENODEV` on null.
