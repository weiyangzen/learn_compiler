# Research: sources/bpf-next/drivers/i2c/busses/i2c-fsi.c

Source group: `group-001909-fc7cf3d159e6`
Grouped report: `Docs/researches/groups/group-001909-fc7cf3d159e6_research.md`

## `sources/bpf-next/drivers/i2c/busses/i2c-fsi.c`
- Purpose: FSI-attached I2C master driver; exposes one `i2c_adapter` per hardware port discovered from controller status and DT child nodes.
- Key symbols: `struct fsi_i2c_ctrl` owns shared FSI device, FIFO size, port list, mutex; `struct fsi_i2c_port` tracks adapter, selected port, transferred byte count; register/bit macros define command, mode, status, FIFO and recovery semantics.
- Flow/dependencies: raw register access goes through `fsi_device_read/write`; `fsi_i2c_xfer()` serializes all transfers with `ctrl->lock`, selects port via `fsi_i2c_set_port()`, starts each `i2c_msg`, then polls `I2C_FSI_STAT` with `fsi_i2c_wait()`; bus recovery hooks wire into generic `i2c_generic_scl_recovery`.
- Risks/study notes: driver is entirely polling-based with controller-global locking, so all ports serialize; reset/abort handling is intricate (`fsi_i2c_abort`, `fsi_i2c_reset_bus`, `fsi_i2c_reset_engine`) and worth tracing first; `get_scl/get_sda` ignore read errors and return sampled bits only.
