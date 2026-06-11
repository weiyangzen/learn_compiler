# Research: sources/bpf-next/drivers/tty/serial/amba-pl011.c

Source group: `group-003380-97bfef119cab`
Grouped report: `Docs/researches/groups/group-003380-97bfef119cab_research.md`

## `sources/bpf-next/drivers/tty/serial/amba-pl011.c`
- Purpose: full-featured AMBA PL011/SBSA UART driver with vendor variants, DMA TX/RX, RS485, earlycon/console support, DT alias handling, and separate SBSA platform-driver entrypoint.
- Important symbols/config: `vendor_data` describes register layout/quirks (`reg_offset`, `fr_*`, `oversampling`, `skip_ibrd_fbrd`, `set_uartclk_rate`, etc.); `struct uart_amba_port` adds interrupt mask, FIFO size, RS485 hrtimers/state, optional DMA state; `amba_pl011_pops` and `sbsa_uart_pops` split normal vs fixed-option SBSA behavior.
- Dependencies: serial core, AMBA bus, platform bus for SBSA, DMAengine, pinctrl PM, clk API, OF/ACPI/SPCR early console plumbing, optional `amba_pl011_data` platform DMA filter hooks.
- Integration role: probe chooses a `vendor_data`, maps resources, configures access width (`UPIO_MEM`/`UPIO_MEM32`), registers shared `ttyAMA`, and exposes console/earlycon paths; runtime IRQ handling arbitrates PIO vs DMA RX/TX, modem events, and RS485 state transitions; suspend/resume is delegated through uart core.
- Risks: very stateful concurrency between IRQs, DMA callbacks, timers, and RS485 hrtimers; vendor errata/workaround paths materially change semantics (`inv_fr`, CTS-event workaround, QDF2400 E44, split `LCRH`); enumeration can become unpredictable when DT mixes aliased and non-aliased serial nodes; TX DMA intentionally avoids very small transfers and the last byte, so behavior depends on FIFO depth and flow-control edge cases.
- Study notes: key control flow is `pl011_startup()`/`pl011_enable_interrupts()`, `pl011_int()`, `pl011_set_termios()`, DMA helpers under `CONFIG_DMA_ENGINE`, and console/earlycon setup (`pl011_console_match()`, `pl011_early_console_setup()`).
