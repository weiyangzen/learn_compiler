# Research: sources/bpf-next/drivers/tty/serial/stm32-usart.c

Source group: `group-003389-183dac927102`
Grouped report: `Docs/researches/groups/group-003389-183dac927102_research.md`

## `sources/bpf-next/drivers/tty/serial/stm32-usart.c`
Main STM32 USART UART driver for F4/F7/H7 variants, built around `stm32_usart_info` tables that map register layouts and feature bits (`has_fifo`, `has_wakeup`, `has_swap`, `uart_enable_bit`). Core logic covers PIO and DMA RX/TX, RS485 direction control, FIFO thresholds, modem GPIO integration, console/earlycon, and runtime/system PM; the main entry points are `stm32_uart_ops`, `stm32_usart_serial_probe/remove`, `stm32_usart_interrupt`, and `stm32_usart_set_termios`. It depends on `serial_core`, `dmaengine`, DT/OF matching, `mctrl_gpio`, pinctrl, clocks, and PM wake IRQs, and integrates as both a `uart_driver` and `platform_driver`. Main risks are variant-dependent `UNDEF_REG` branches, complicated DMA↔PIO fallback/error handling, global port state via `stm32_ports[]` indexed from DT aliases, and delicate ordering around RX status clearing, RS485 polarity updates, and suspend/wakeup transitions; study flow should start at probe, then termios setup, then IRQ/DMA receive/transmit paths.
