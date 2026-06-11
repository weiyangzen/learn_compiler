# Research: sources/bpf-next/drivers/tty/serial/pxa.c

Source group: `group-003385-7634b4d635dd`
Grouped report: `Docs/researches/groups/group-003385-7634b4d635dd_research.md`

## `sources/bpf-next/drivers/tty/serial/pxa.c`
- Purpose: PXA/MMP platform UART driver, intentionally separate from 8250 to carry PXA-specific quirks, console support, OF probing, and clock-managed PM.
- Important state: `struct uart_pxa_port` caches `ier/lcr/mcr`, a break flag for console interaction, a clock handle, and a short port name; accesses use 32-bit MMIO with register offsets shifted by 2.
- Data path: `serial_pxa_irq()` reads IIR/LSR, services RX with `receive_chars()`, modem status with `check_modem_status()`, and TX with `transmit_chars()`; RX handling includes documented workarounds for PXA27x errata by disabling/re-enabling `UART_IER_RTOIE` around FIFO draining.
- Configuration: `serial_pxa_set_termios()` sets character format, divisor, FIFO mode (`UART_FCR_PXAR1/8/32` based on effective clock/divisor), CTS flow control via `UART_MCR_AFE`, status masks, and includes a DLL readback check for PXA27x errata #75.
- Startup/shutdown: `serial_pxa_startup()` fetches the current UART clock, requests IRQ, clears FIFOs/interrupt state, seeds `OUT2`, and enables `RLSI/RDI/RTOIE/UUE`; shutdown frees IRQ, disables interrupts, drops `OUT2`, and clears FIFOs.
- Integration role: probe gets MMIO/IRQ/clock, optionally line number from DT alias `serial`, maps registers with `ioremap`, stores the port in `serial_pxa_ports[]`, and registers with serial core; suspend/resume simply delegate to `uart_suspend_port()` / `uart_resume_port()`.
- Risks/study notes: visible probe path does not show a remove function, so lifetime is effectively module-init/platform-driver-only in this slice; console write uses raw `clk_enable/clk_disable` while runtime PM is otherwise simple; port numbering is capped at four and enforced against the static `serial_pxa_ports[]` array.
