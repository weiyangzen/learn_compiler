# Research: sources/bpf-next/drivers/i2c/busses/i2c-stm32f4.c

Source group: `group-001915-14c1e1653c46`
Grouped report: `Docs/researches/groups/group-001915-14c1e1653c46_research.md`

## `sources/bpf-next/drivers/i2c/busses/i2c-stm32f4.c`
- Purpose: STM32F4 I2C master driver for the older STM32 controller block, using separate event/error IRQs and a stateful interrupt-driven transfer engine.
- Important symbols/config: `struct stm32f4_i2c_dev` tracks adapter/clock/speed/current message; `stm32f4_i2c_hw_config()` programs CR2/TRISE/CCR from parent clock and chosen speed; `stm32f4_i2c_handle_rx_addr()`, `stm32f4_i2c_handle_read()`, and `stm32f4_i2c_handle_rx_done()` implement the tricky 1/2/3/N-byte receive rules from the hardware/I2C spec; `stm32f4_i2c_isr_event()` and `stm32f4_i2c_isr_error()` split normal state progression from error cleanup. DT selects `"st,stm32f4-i2c"` and optional `clock-frequency`.
- Dependencies/integration: Uses platform MMIO, reset controller, enabled clock, OF IRQ mapping, and I2C core. Probe performs a hardware reset pulse before bus registration.
- Risks/study notes: Read handling is the main complexity and most likely regression area because ACK/POS/STOP/START sequencing changes by remaining byte count. Timeout/error recovery is completion-based but does not appear to reinitialize hardware on every failure, so interrupt ordering matters.
