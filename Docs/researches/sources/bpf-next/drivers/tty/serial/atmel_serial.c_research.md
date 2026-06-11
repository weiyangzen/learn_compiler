# Research: sources/bpf-next/drivers/tty/serial/atmel_serial.c

Source group: `group-003380-97bfef119cab`
Grouped report: `Docs/researches/groups/group-003380-97bfef119cab_research.md`

## `sources/bpf-next/drivers/tty/serial/atmel_serial.c`
- Purpose: large Atmel AT91 USART/UART driver supporting PIO, PDC, DMA, FIFOs, RS485, ISO7816, modem GPIOs, suspend/wakeup handling, console/earlycon, and multiple naming modes (`ttyAT` or `ttyS` depending on config).
- Important symbols/config: `struct atmel_uart_port` carries clocks, DMA/PDC buffers and channels, tasklets, RX ring, modem GPIOs, FIFO thresholds, suspend bookkeeping, and function pointers selecting RX/TX backend (`prepare_*`, `schedule_*`, `release_*`); `atmel_pops` is the serial-core interface; DT booleans `atmel,use-dma-rx/tx` and property `atmel,fifo-size` materially change behavior.
- Dependencies: serial core, clk/gclk APIs, DMAengine, Atmel PDC registers, mctrl GPIO helper, platform-device parent/MFD wrapper, OF aliases, PM/wakeup framework, console and earlycon support.
- Integration role: probe borrows resources from the parent USART MFD device, chooses a free static port, enables clocks, detects FIFO/IP capabilities, initializes RS485/GPIO state, allocates RX buffering, then registers the port; startup configures IRQs, tasklets, optional DMA/PDC, FIFO thresholds, and timeout handling; interrupt handling splits into receive/status/transmit helpers and defers heavy RX/TX work to tasklets.
- Risks: this is the most stateful file in the set, with many mode combinations and suspend interactions; half-duplex RS485 and ISO7816 both alter TX completion semantics (`tx_done_mask`, `hd_start_rx`); GCLK vs peripheral-clock baud generation, FIFO thresholds, and USART-vs-UART feature detection are all hardware-version sensitive; pending IRQ state is latched during suspend and replayed on resume, so ordering bugs here would be subtle.
- Study notes: read `atmel_set_ops()` first to know which backend is active, then `atmel_startup()`, `atmel_interrupt()`, `atmel_set_termios()`, and the DMA/PDC helpers; `atmel_get_ip_name()` is the visible hardware-capability classifier.
