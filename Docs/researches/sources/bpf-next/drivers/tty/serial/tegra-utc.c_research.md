# Research: sources/bpf-next/drivers/tty/serial/tegra-utc.c

Source group: `group-003389-183dac927102`
Grouped report: `Docs/researches/groups/group-003389-183dac927102_research.md`

## `sources/bpf-next/drivers/tty/serial/tegra-utc.c`
MMIO UART Trace Controller driver for newer Tegra hardware, with separate TX/RX register windows, interrupt-driven FIFO servicing, console support, and earlycon support. Important symbols are the `TEGRA_UTC_*` register definitions, `struct tegra_utc_port`, TX/RX init helpers, `tegra_utc_isr`, `tegra_utc_tx_chars`, `tegra_utc_rx_chars`, and the nbcon console methods; integration is via a global `uart_driver`, OF match data carrying FIFO size, named `tx`/`rx` resources, and required `tx-threshold`/`rx-threshold` firmware properties. Dependencies are `serial_core`, platform/property APIs, polling helpers, and tty flip-buffer handling. Main risks are strict hardcoded 8-N-1 behavior in `set_termios`, partial shutdown semantics, tx/rx interrupt-mask bookkeeping that must stay consistent with FIFO state, and a visible probe bug where failure from `tegra_utc_setup_port()` is logged but not returned before registration continues; study init/probe first, then ISR flow, then console/earlycon paths.
