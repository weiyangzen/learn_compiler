# Research: sources/bpf-next/drivers/i2c/i2c-dev.c

Source group: `group-001917-917248caca0d`
Grouped report: `Docs/researches/groups/group-001917-917248caca0d_research.md`

## `sources/bpf-next/drivers/i2c/i2c-dev.c`
- Purpose: `/dev/i2c-*` character-device interface exposing raw I2C/SMBus access to userspace.
- Important symbols: `struct i2c_dev`; file ops `i2cdev_read()`, `i2cdev_write()`, `i2cdev_ioctl()`; ioctl helpers `i2cdev_ioctl_rdwr()` and `i2cdev_ioctl_smbus()`; bus notifier hooks that create/remove device nodes per adapter.
- Configuration/data flow: open allocates an anonymous unregistered `i2c_client`; `I2C_SLAVE`/`I2C_TENBIT`/`I2C_PEC` mutate only that per-fd client; `I2C_RDWR` copies message arrays and payloads from userspace and marks them `I2C_M_DMA_SAFE`.
- Dependencies: core adapter lookup via `i2c_get_adapter()`, transfer/SMBus entry points, class/cdev infrastructure, compat ioctl translation, and bus notifications from `i2c_bus_type`.
- Integration role: bridges userspace tools and test code into the same adapter transfer paths the kernel uses.
- Risks: address-busy policy intentionally differs from core instantiation rules by allowing access to unbound clients; large-copy and `I2C_M_RECV_LEN` handling are correctness-sensitive; timeouts/retries are set on the shared adapter, not just one fd.
- Study notes: focus on ioctl paths, not `read()`/`write()`, because `I2C_RDWR` and `I2C_SMBUS` are the richer ABI and explain how userspace maps onto kernel I2C messages.
