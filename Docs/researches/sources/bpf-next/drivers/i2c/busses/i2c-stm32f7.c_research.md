# Research: sources/bpf-next/drivers/i2c/busses/i2c-stm32f7.c

Source group: `group-001915-14c1e1653c46`
Grouped report: `Docs/researches/groups/group-001915-14c1e1653c46_research.md`

## `sources/bpf-next/drivers/i2c/busses/i2c-stm32f7.c`
- Purpose: Full-featured STM32F7/MP1/MP2x I2C/SMBus driver supporting master transfers, atomic polling mode, DMA, SMBus protocols with PEC, slave mode, wakeup, runtime PM, and SoC-specific timing/FMP setup.
- Important symbols/config: `struct stm32f7_i2c_dev` is the central state container for adapter, master/slave state, timing setup, DMA, SMBus mode, wakeup, and backed-up registers; `stm32f7_i2c_compute_timing()` searches valid timing tuples against I2C spec constraints plus analog/digital filter delays; `stm32f7_i2c_xfer_core()` and `stm32f7_i2c_xfer_msg()` program CR1/CR2, optionally arm DMA, and complete via IRQ or polling; `stm32f7_i2c_smbus_xfer_msg()` and `stm32f7_i2c_smbus_rep_start()` layer SMBus protocol framing on top of the same engine; slave support centers on `stm32f7_i2c_slave_*()` and address slots in `OAR1/OAR2`. DT flags include `smbus`, `smbus-alert`, `wakeup-source`, `i2c-analog-filter`, `i2c-digital-filter`, and optional `st,syscfg-fmp`.
- Dependencies/integration: Integrates with DMA helpers from `i2c-stm32.[ch]`, regmap/syscon for fast-mode-plus bits, runtime/system PM, pinctrl, reset control, SMBus alert/host-notify helpers, and I2C slave framework.
- Risks/study notes: This is the most state-rich file in the set; master/slave/SMBus/DMA paths share IRQ handling, so mode flags such as `master_mode`, `use_dma`, `smbus`, and `atomic` are critical. Timing computation may downgrade requested speeds if no legal solution exists. Good study order is timing setup, master IRQ flow, DMA callback lifetime, then slave/SMBus extensions.
