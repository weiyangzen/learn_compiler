# Research: sources/bpf-next/drivers/i2c/busses/i2c-mxs.c

Source group: `group-001911-3918463718f3`
Grouped report: `Docs/researches/groups/group-001911-3918463718f3_research.md`

## `sources/bpf-next/drivers/i2c/busses/i2c-mxs.c`
- Purpose: Freescale/NXP MXS I2C master driver for i.MX23/i.MX28, combining DMA for most transfers with PIO for short ones.
- Device model: `mxs_i2c_dev` tracks controller version, timing registers, last command status, adapter, and DMA resources. `MXS_I2C_V1` vs `V2` changes register offsets and also drives special reset behavior.
- Initialization/reset: `mxs_i2c_reset()` calls `stmp_reset_block()`, writes derived timing registers, and enables master IRQ sources. `mxs_i2c_derive_timing()` computes timing0/1/2 from a hardcoded 24 MHz block clock and requested `clock-frequency`.
- Transfer model: `mxs_i2c_xfer_msg()` selects PIO for short reads/writes and DMA otherwise. PIO write uses clock stretching and packed 32-bit DATA writes; DMA path builds descriptor chains for “select + write/read” sequences and completes via DMA callback plus IRQ error status.
- Dependencies/integration: OF matching for i.MX23/i.MX28, DMAengine/MXS DMA flags, stmp reset helper, IRQ completion, and standard numbered adapter registration.
- Risks: the driver contains explicit hardware workarounds, especially for i.MX23, where the block is reset after every transfer to avoid documented misbehavior. PIO read is limited to <=4 bytes; mixed DMA/PIO fail paths and timeout cleanup are nontrivial.
- Study notes: useful for studying a bus driver that uses DMAengine descriptor chaining to encode bus protocol stages instead of only moving payload bytes.
