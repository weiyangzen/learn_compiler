# Research: sources/bpf-next/drivers/fsi/i2cr-scom.c

Source group: `group-001304-ca21238ba8ae`
Grouped report: `Docs/researches/groups/group-001304-ca21238ba8ae_research.md`

## `sources/bpf-next/drivers/fsi/i2cr-scom.c`
Purpose: alternate SCOM char-device driver layered on an I2C-responder-backed FSI master instead of direct FSI register programming.

Important symbols: `struct i2cr_scom` holds a `device`, `cdev`, and `struct fsi_master_i2cr *`. File ops are minimal: `i2cr_scom_read()`/`write()` require 8-byte transfers and dispatch to `fsi_master_i2cr_read()` / `_write()`, with the file offset cast to a 32-bit address.

Dependencies/integration: depends on `fsi-master-i2cr.h`, `fsi-slave.h`, the FSI char-device type, and the FSI slave’s `master` pointer. `i2cr_scom_probe()` only binds if `is_fsi_master_i2cr(fsi_dev->slave->master)` succeeds, then allocates an FSI minor in the SCOM namespace.

Risks/study notes: unlike `fsi-scom.c`, there is no ioctl/raw-status/reset ABI and no explicit locking beyond what the underlying master provides. `device_initialize(&scom->dev)` is used without a visible custom release callback here, so lifetime conventions depend on `fsi_cdev_type` / device-core behavior outside this excerpt.
