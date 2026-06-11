# Research: sources/bpf-next/include/linux/i3c/device.h

Source group: `group-003762-005a6a124636`
Grouped report: `Docs/researches/groups/group-003762-005a6a124636_research.md`

## `sources/bpf-next/include/linux/i3c/device.h`
Purpose: public I3C device/driver API covering identification, transfers, IBI setup, and mixed I2C/I3C driver registration. Important symbols: `enum i3c_error_code`, `enum i3c_xfer_mode`, `struct i3c_xfer`, PID/BCR parsing macros, `struct i3c_device_info`, `struct i3c_driver`, registration helpers (`i3c_driver_register`, `module_i3c_driver`, `i3c_i2c_driver_register`), transfer API `i3c_device_do_xfers()`, info getters, and IBI request/enable/disable APIs. Dependencies/integration: bridges the device model, module system, I2C core, and I3C core so device drivers can bind to I3C peripherals and optionally dual-register with I2C support. Risks/study notes: many operations are `CONFIG_I3C`-gated and return `-EOPNOTSUPP`/0 otherwise; transfer buffers must be DMA-able; matching macros (`I3C_DEVICE`, `I3C_CLASS`) encode how driver tables bind using manufacturer/part/DCR fields, which is the first thing to inspect in I3C client drivers.
