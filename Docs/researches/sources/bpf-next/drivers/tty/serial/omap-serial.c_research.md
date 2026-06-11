# Research: sources/bpf-next/drivers/tty/serial/omap-serial.c

Source group: `group-003385-7634b4d635dd`
Grouped report: `Docs/researches/groups/group-003385-7634b4d635dd_research.md`

## `sources/bpf-next/drivers/tty/serial/omap-serial.c`
- Purpose: full `uart_driver`/`platform_driver` for TI OMAP UARTs, split from 8250 to handle OMAP-specific register programming, PM/runtime PM, RS-485, optional wake IRQs, and revision errata.
- Important state: `struct uart_omap_port` caches UART registers (`ier/lcr/mcr/fcr/efr/dll/dlh/mdr1/scr/wer`), PM QoS state, RS-485 GPIO, feature/errata flags, and optional DMA bookkeeping in `struct uart_omap_dma` (the visible excerpt defines DMA state but this slice mostly exercises PIO paths).
- Key register/control logic: `serial_omap_set_termios()` is the core bring-up path, reprogramming LCR/EFR/MCR/FCR/SCR/MDR1/divisors and flow control; baud mode selection uses `serial_omap_baud_is_mode16()` and `serial_omap_get_divisor()` to choose 13x vs 16x oversampling.
- Interrupt/data path: `serial_omap_irq()` decodes IIR types and dispatches to modem-status, TX, RX-data, and RX-line-status handlers; RX error and RS-485 self-echo filtering are split between `serial_omap_rlsi()` and `serial_omap_rdi()`.
- Integration points: device tree probing (`irq_of_parse_and_map`, `of_alias_get_id`, `clock-frequency`), platform data callbacks (`get_context_loss_count`, `enable_wakeup`), serial core (`uart_add_one_port`, `uart_ops`), console/earlycon, GPIO descriptors for RS-485 RTS, and runtime/system PM ops.
- Revision handling: `omap_serial_fill_features_erratas()` reads `UART_OMAP_MVER` and sets `UART_ERRATA_i202_MDR1_ACCESS`, `UART_ERRATA_i291_DMA_FORCEIDLE`, and `OMAP_UART_WER_HAS_TX_WAKEUP`; `serial_omap_mdr1_errataset()` is the explicit workaround for MDR1 access corruption.
- Risks/study notes: register sequencing is fragile and mode-dependent; several paths rely on cached register shadows being authoritative after context loss; RS-485 toggling uses blocking `mdelay()` in TX start/stop; probe error paths clean PM/QoS state, but DMA members are only partially exercised in the visible code and deserve separate tracing if subset A later includes the DMA paths.
