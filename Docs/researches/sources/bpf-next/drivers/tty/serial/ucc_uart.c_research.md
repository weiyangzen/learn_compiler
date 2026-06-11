# Research: sources/bpf-next/drivers/tty/serial/ucc_uart.c

Source group: `group-003390-e65b13446af5`
Grouped report: `Docs/researches/groups/group-003390-e65b13446af5_research.md`

## `sources/bpf-next/drivers/tty/serial/ucc_uart.c`
- Purpose: Freescale QUICC Engine UART driver, including optional “Soft-UART” microcode support for QE parts that need firmware-backed UART mode.
- Core state is `struct uart_qe_port`, which combines `uart_port` with QE/UCC hardware descriptors, parameter RAM view (`ucc_uart_pram`), DMA-coherent buffer pools, RX/TX buffer descriptor rings, and `ucc_slow` library state.
- Important configuration: hard cap of four ports (`UCC_MAX_UART`), four RX and four TX BDs per port, 32-byte per-BD buffers, and close-drain timeout `UCC_WAIT_CLOSING`. Soft-UART globals `soft_uart` and `firmware_loaded` affect probe/startup behavior across all instances.
- TX/RX integration is BD-ring based: `qe_uart_tx_pump()` copies tty FIFO data into available TX BDs; `qe_uart_int_rx()` walks completed RX BDs, translating BD status bits into tty flags; `qe_uart_int()` acks QE events and dispatches RX/TX/break handling.
- Hardware initialization is split: `qe_uart_request_port()` allocates UCC slow-port resources plus coherent DMA buffers; `qe_uart_initbd()` lays out RX/TX descriptor rings; `qe_uart_init_ucc()` programs parameter RAM, GUMR registers, and issues QE init commands.
- Device-tree integration is central in `ucc_uart_probe()`: reads `reg`, `cell-index` or `device-id`, `rx-clock-name`, `tx-clock-name`, `port-number`, IRQ, QE `brg-frequency`/`bus-frequency`, and optionally `soft-uart`. Probe also ties into the QE library for clock-source mapping and BRG setup.
- Firmware path on PPC32: `soft_uart_init()` detects `soft-uart`, checks existing QE firmware, otherwise requests a SoC/revision-specific blob asynchronously via `request_firmware_nowait()`. `qe_uart_startup()` rejects Soft-UART startup until `firmware_loaded` is true.
- Risks: `firmware_loaded` and `soft_uart` are global, not per-port, so mixed hardware/mode scenarios are coupled. `qe_uart_request_port()` allocates DMA buffers after `ucc_slow_init()` but visible failure paths do not free `ucc_slow` state there. Probe stores a QE node reference in `qe_port->np` and separately overwrites local `np`, so ownership tracking is subtle.
- Study notes: this driver depends heavily on the Freescale QE support stack (`ucc_slow_*`, `qe_issue_cmd`, `qe_setbrg`, firmware helpers) and is closer to a DMA/network-style ring driver than a simple FIFO UART.
