# Research: sources/bpf-next/include/uapi/linux/i2c-dev.h

Source group: `group-003871-7bd4cbe62564`
Grouped report: `Docs/researches/groups/group-003871-7bd4cbe62564_research.md`

## `sources/bpf-next/include/uapi/linux/i2c-dev.h`
Purpose: Character-device ioctl ABI for `/dev/i2c-*`.
Important symbols: ioctl numbers `I2C_RETRIES`, `I2C_TIMEOUT`, `I2C_SLAVE`, `I2C_FUNCS`, `I2C_RDWR`, `I2C_SMBUS`; structs `i2c_smbus_ioctl_data` and `i2c_rdwr_ioctl_data`; max message count constants.
Dependencies/integration: Includes types/compiler headers but relies on declarations from `i2c.h` such as `struct i2c_msg` and `union i2c_smbus_data`.
Risks/study notes: `__user` annotations appear in UAPI struct members, documenting pointer semantics. Combined transfers via `I2C_RDWR` are capped at 42 messages, a hard ABI/runtime limit.
