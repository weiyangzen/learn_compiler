# Research: sources/bpf-next/drivers/input/mouse/synaptics_i2c.c

Source group: `group-002028-58a223526bd9`
Grouped report: `Docs/researches/groups/group-002028-58a223526bd9_research.md`

## `sources/bpf-next/drivers/input/mouse/synaptics_i2c.c`
- Purpose: legacy SMBus/I2C Synaptics touchpad driver that exposes the device as a relative mouse, with IRQ-driven or polling-based input collection.
- Important symbols/config: module params `no_decel`, `reduce_report`, `no_filter`, `polling_req`, `scan_rate`; register accessors `synaptics_i2c_reg_get/set()`, config/reset path `synaptics_i2c_reset_config()`, work loop `synaptics_i2c_work_handler()`, PM callbacks, and `synaptics_i2c_probe()`.
- Dependencies/integration/risk: depends on SMBus page-select register protocol, delayed work, PM, IRQ, and input core; integrates as an `i2c_driver` with one relative-motion `input_dev`; risk areas are global module params affecting all devices, minimal locking by design, silent fallback from IRQ to polling, and sparse feature support compared with RMI/InterTouch paths.
