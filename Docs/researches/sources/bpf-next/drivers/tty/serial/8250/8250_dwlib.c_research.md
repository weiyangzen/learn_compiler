# Research: sources/bpf-next/drivers/tty/serial/8250/8250_dwlib.c

Source group: `group-003376-275a30622ffc`
Grouped report: `Docs/researches/groups/group-003376-275a30622ffc_research.md`

## `sources/bpf-next/drivers/tty/serial/8250/8250_dwlib.c`
- **Purpose:** Shared helper library for DesignWare 8250 variants: extended-register access, fractional divisor support, RS485/addressing support, and feature discovery via CPR/UCV/DLF registers.
- **Important symbols/config:** `dw8250_do_set_termios()`, `dw8250_setup_port()`, `dw8250_get_divisor()/set_divisor()`, RS485 helpers (`dw8250_rs485_config`, `dw8250_rs485_set_addr`), extended register definitions like `DW_UART_DLF`, `DW_UART_TCR`, `DW_UART_CPR`.
- **Dependencies:** 8250 core and DesignWare-specific extended registers; property API for RS485 polarity.
- **Integration role:** Called from `8250_dw.c` to augment a generic 8250 port with DesignWare-specific capabilities like hardware RS485, fractional divisors, FIFO sizing, and IRDA/AFE capability bits.
- **Risks:** RS485/address register programming has ordering constraints around receive enable state. The code preserves firmware-programmed DLF and treats missing CPR specially, so feature discovery can vary by platform.
- **Study notes:** `dw8250_setup_port()` is the key routine: it decides whether the UART gets hardware RS485, fractional divisor hooks, and how large the FIFO is.
