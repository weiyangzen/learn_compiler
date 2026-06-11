# Research: sources/bpf-next/drivers/tty/serial/stm32-usart.h

Source group: `group-003389-183dac927102`
Grouped report: `Docs/researches/groups/group-003389-183dac927102_research.md`

## `sources/bpf-next/drivers/tty/serial/stm32-usart.h`
Hardware/driver contract header for the STM32 driver: it defines per-SoC register-offset/config structs, register bitfields for multiple USART generations, DMA buffer sizes, `struct stm32_port`, and the global `stm32_ports[]`/`stm32_usart_driver` declarations used by the C file. Important configuration symbols are `USART_*` register masks, `STM32_MAX_PORTS`, `RX_BUF_L`, `TX_BUF_L`, and the feature flags embedded in `stm32_usart_config`. Its integration role is low-level ABI description for the MMIO programming model plus the in-memory per-port state shared across probe/IRQ/console/PM paths. The main thing to watch is that this header contains file-scope `static` objects, so it is clearly intended for single-driver inclusion; it also multiplexes F4/F7/H7 meanings into common macros, which makes register interpretation variant-sensitive.
