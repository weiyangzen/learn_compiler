# Research: sources/bpf-next/drivers/tty/serial/tegra-tcu.c

Source group: `group-003389-183dac927102`
Grouped report: `Docs/researches/groups/group-003389-183dac927102_research.md`

## `sources/bpf-next/drivers/tty/serial/tegra-tcu.c`
Mailbox-backed UART driver for NVIDIA Tegra Combined UART, modeling serial I/O as packed mailbox messages instead of direct FIFO MMIO. Key symbols are `struct tegra_tcu`, the 3-byte mailbox packing helpers (`TCU_MBOX_*`), `tegra_tcu_write*`, `tegra_tcu_receive`, and the minimal `uart_ops`; probe allocates mailbox channels, registers a per-device `uart_driver`, adds one port, and optionally registers a console. Dependencies are the mailbox framework, `serial_core`, OF platform matching, and tty flip-buffer APIs. Main risks are the unusually per-instance `uart_driver` registration model, stubbed-out modem/termios semantics, synchronous TX draining in `start_tx`, and RX callback assumptions about `port.state`; the main study path is probe/setup, then mailbox TX packing and RX callback delivery.
