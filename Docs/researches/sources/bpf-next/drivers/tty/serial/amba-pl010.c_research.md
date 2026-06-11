# Research: sources/bpf-next/drivers/tty/serial/amba-pl010.c

Source group: `group-003380-97bfef119cab`
Grouped report: `Docs/researches/groups/group-003380-97bfef119cab_research.md`

## `sources/bpf-next/drivers/tty/serial/amba-pl010.c`
- Purpose: legacy AMBA PL010 UART driver layered on `serial_core`; manages up to `UART_NR` ports, optional console (`ttyAM`), and AMBA probe/remove lifecycle.
- Important symbols/config: `struct uart_amba_port` wraps `uart_port` plus `clk`, `amba_device`, platform hooks (`amba_pl010_data`); `amba_pl010_pops` wires core callbacks; `pl010_set_termios()` derives `LCRH/LCRM/LCRL/CR`; `CONFIG_SERIAL_AMBA_PL010_CONSOLE` enables console path and sysrq.
- Dependencies: Linux serial core, AMBA bus, clock API, TTY flip buffer, optional platform `set_mctrl()` callback for external GPIO-backed modem outputs the hardware lacks.
- Integration role: `pl010_probe()` allocates/devm-maps MMIO, grabs the UART clock, lazily registers the shared `uart_driver`, then `uart_add_one_port()` publishes the tty; IRQ path fans into RX/TX/modem-status helpers; suspend/resume delegates to `uart_suspend_port()`/`uart_resume_port()`.
- Risks/study notes: hardware lacks RI/DTR/RTS, so modem control is partial unless board code fills the gap; `pl010_disable_ms()` relies on direct cast instead of `container_of()`; termios programming is order-sensitive (`LCRM/LCRL` before `LCRH`); console path uses direct clock enable/disable around polled writes and assumes port indexing in `amba_ports[]` stays coherent.
