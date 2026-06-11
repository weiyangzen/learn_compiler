# Research: sources/bpf-next/drivers/media/pci/mgb4/mgb4_i2c.c

Source group: `group-002169-b8328672e4ab`
Grouped report: `Docs/researches/groups/group-002169-b8328672e4ab_research.md`

## `sources/bpf-next/drivers/media/pci/mgb4/mgb4_i2c.c`
- **Purpose/integration:** Shared I2C utility layer for serializer/deserializer/extender devices. Supports both standard 8-bit SMBus access and custom 16-bit register-addressed transfers, plus masked writes and table-driven configuration via `mgb4_i2c_configure()`.
- **Risks/study notes:** The write helper only supports up to two payload bytes because of a fixed 4-byte local buffer, though all visible users write single bytes. Return-code normalization is clean: short transfers become `-EREMOTEIO`.
