# Research: sources/bpf-next/drivers/i2c/muxes/i2c-mux-pca954x.c

Source group: `group-001918-a52d863ee8c6`
Grouped report: `Docs/researches/groups/group-001918-a52d863ee8c6_research.md`

## `sources/bpf-next/drivers/i2c/muxes/i2c-mux-pca954x.c`
- Purpose: I2C mux/switch driver for NXP PCA954x/PCA984x and compatible Maxim MAX735x/MAX736x parts. It exposes downstream channels as child I2C adapters through `i2c-mux`.
- Important symbols/config: `chips[]` is the device capability table (`nchans`, mux vs switch, `enable` bit, IRQ support, optional `i2c_device_identity` checks). `pca954x_regval()` encodes channel selection differently for muxes vs switches. `idle_state` supports `MUX_IDLE_AS_IS`, `MUX_IDLE_DISCONNECT`, or a fixed channel.
- Dependencies: Linux I2C core/SMBus helpers, `i2c-mux` core, regulator/reset/gpio frameworks, DT/OF matching, IRQ domains, device properties like `idle-state`, `i2c-mux-idle-disconnect`, and Maxim-specific booleans.
- Integration role: `pca954x_probe()` powers the chip, optionally deasserts reset, validates device identity, initializes the register, optionally builds a nested IRQ domain, then creates one adapter per channel. Resume replays `pca954x_init()` to restore hardware state.
- Risks: channel state caching (`last_chan`) assumes exclusive control of the chip register; writes on probe/resume are used as presence tests and can fail as `-ENODEV`; IRQ support exists only for chips flagged `has_irq`; MAX7357 enhanced mode depends on `I2C_FUNC_SMBUS_WRITE_BYTE_DATA`.
- Study notes: `pca954x_reg_write()` intentionally bypasses the normal transfer path to avoid re-locking the parent adapter; sysfs `idle_state` mutates live hardware under `i2c_lock_bus()`; cleanup disables the regulator and disposes IRQ mappings.
