# Research: sources/bpf-next/include/uapi/linux/i2c.h

Source group: `group-003871-7bd4cbe62564`
Grouped report: `Docs/researches/groups/group-003871-7bd4cbe62564_research.md`

## `sources/bpf-next/include/uapi/linux/i2c.h`
Purpose: Core I2C/SMBus transaction and capability definitions shared by kernel and userspace.
Important symbols: `struct i2c_msg` and its flags, adapter capability bits `I2C_FUNC_*`, `union i2c_smbus_data`, read/write markers, and SMBus transaction type constants `I2C_SMBUS_*`.
Dependencies/integration: Fundamental protocol header used by `i2c-dev.h` and in-kernel adapter/client code.
Risks/study notes: Documentation in comments is unusually rich and should be treated as behavioral contract. `I2C_M_RECV_LEN` changes length semantics dynamically, so buffer sizing and capability checks are essential.
