# Research: sources/bpf-next/include/linux/i2c-smbus.h

Source group: `group-003762-005a6a124636`
Grouped report: `Docs/researches/groups/group-003762-005a6a124636_research.md`

## `sources/bpf-next/include/linux/i2c-smbus.h`
Purpose: SMBus-specific helper APIs layered on I2C, especially SMBus Alert, Host Notify, and SPD write-protect registration. Important symbols: `struct i2c_smbus_alert_setup`, `i2c_new_smbus_alert_device()`, `i2c_handle_smbus_alert()`, slave host-notify device helpers, and DMI-gated SPD write enable/disable registration. Dependencies/integration: used by adapter drivers and SMBus-capable subsystems to instantiate alert responders or host-notify helpers on top of the I2C core. Risks/study notes: most functionality is compile-time gated with stubs/`ERR_PTR(-ENOSYS)`; alert interrupt handling responsibility is deliberately split between the helper and the bus driver depending on `irq`.
