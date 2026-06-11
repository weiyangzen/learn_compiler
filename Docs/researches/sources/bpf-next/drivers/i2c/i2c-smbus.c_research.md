# Research: sources/bpf-next/drivers/i2c/i2c-smbus.c

Source group: `group-001917-917248caca0d`
Grouped report: `Docs/researches/groups/group-001917-917248caca0d_research.md`

## `sources/bpf-next/drivers/i2c/i2c-smbus.c`
- Purpose: extra SMBus-oriented features layered on the always-built SMBus core: SMBALERT handling, SMBus host-notify slave emulation, and DMI-based SPD auto-instantiation.
- Important symbols: alert driver `smbalert_driver`; alert dispatch helpers `smbus_do_alert()`/`smbus_do_alert_force()` and `i2c_handle_smbus_alert()`; host-notify helpers `i2c_new_slave_host_notify_device()`/`i2c_free_slave_host_notify_device()`; SPD helpers `i2c_register_spd_*()`.
- Configuration/data flow: SMBALERT uses ARA address `0x0c`, threaded IRQ or GPIO-derived IRQ, and per-device driver `alert()` callbacks; host-notify uses a slave client at `0x08`; SPD selection maps DMI memory types to driver names like `spd`, `ee1004`, or `spd5118`.
- Dependencies: SMBus byte operations, slave-core support under `CONFIG_I2C_SLAVE`, GPIO/IRQ infrastructure, DMI under `CONFIG_DMI`, and driver callbacks on bound I2C client drivers.
- Integration role: optional subsystem pieces that concrete platform adapters can enable automatically from `i2c-core-base.c` via `i2c_setup_smbus_alert()` or via explicit helper calls.
- Risks: alert routing falls back to broadcasting handlers if repeated unresolved alerts occur; SPD auto-instantiation is heuristic and intentionally limited to certain memory types and slot counts.
- Study notes: separate the three concerns mentally: ARA/alerts, host-notify slave reception, and SPD enumeration are independent features sharing this file.
