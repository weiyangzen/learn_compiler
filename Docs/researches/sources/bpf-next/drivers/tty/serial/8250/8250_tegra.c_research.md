# Research: sources/bpf-next/drivers/tty/serial/8250/8250_tegra.c

Source group: `group-003379-a7cc5a864ada`
Grouped report: `Docs/researches/groups/group-003379-a7cc5a864ada_research.md`

## `sources/bpf-next/drivers/tty/serial/8250/8250_tegra.c`
- Purpose: platform driver for NVIDIA Tegra UARTs that are serviced by the generic 8250 stack but need Tegra-specific break handling, reset, and clock sequencing.
- Important symbols/config: `struct tegra_uart` keeps `clk`, reset control, and registered line. Probe sets `PORT_TEGRA`, fixed-port/fixed-type flags, `UPIO_MEM32`, `regshift = 2`, and `handle_break = tegra_uart_handle_break()`. PM hooks gate the clock around `serial8250_suspend_port()` / `serial8250_resume_port()` unless the UART is an active console with suspend disabled.
- Dependencies: OF (`"nvidia,tegra20-uart"`), ACPI (`"NVDA0100"`), reset controller, clock framework, platform MMIO resource mapping, and 8250 registration helpers.
- Integration role: another thin SoC wrapper. It does not override the normal 8250 datapath; instead it registers a pretyped `PORT_TEGRA`, which `8250_port.c` recognizes for Tegra-specific FIFO defaults and `UART_BUG_NOMSR` assignment during config.
- Risks: probe only enables the clock if `uart_read_port_properties()` or firmware did not supply `uartclk`; that makes firmware-provided clock rates significant. Error unwinding must keep reset/clock state consistent. Break handler drains RX while LSR error bits persist, so a stuck condition can consume timeout budget.
- Study notes: compare its use of `handle_break` with generic `serial8250_read_char()` break processing; Tegra needs pre-cleanup before generic RX logic.
