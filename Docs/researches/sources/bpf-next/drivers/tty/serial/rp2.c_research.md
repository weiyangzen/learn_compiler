# Research: sources/bpf-next/drivers/tty/serial/rp2.c

Source group: `group-003386-01eff32783bd`
Grouped report: `Docs/researches/groups/group-003386-01eff32783bd_research.md`

## `sources/bpf-next/drivers/tty/serial/rp2.c`
Purpose: PCI serial driver for Comtrol RocketPort EXPRESS/INFINITY multiport cards. It maps FPGA/ASIC register spaces, loads microcode firmware, creates many `uart_port`s per card, and multiplexes per-channel interrupts across shared ASIC IRQ state.

Important symbols/configuration:
- `struct rp2_card` owns PCI BAR mappings, port array, minor allocation, and shared IRQ lock.
- `struct rp2_uart_port` tracks per-channel MMIO bases: per-port registers and per-port microcode region.
- Hardware constants split BAR0 (global FPGA IRQ control) and BAR1 (ASIC/port/ucode spaces); cards can expose up to 32 ports.
- Firmware dependency is mandatory: `RP2_FW_NAME = "rp2.fw"`; `rp2_init_port` copies up to `RP2_UCODE_BYTES` bytes into each port’s ucode block.
- Serial ops cover normal line discipline features: modem control, flow control, break, termios, RX/TX FIFO service, status IRQs.

Dependencies/integration:
- PCI-managed resource APIs (`pcim_*`), shared IRQ via `devm_request_irq`, `request_firmware`, and standard serial-core registration.
- Device capability comes from PCI ID `driver_data` via `RP_CAP(ports, smpte)`.
- Minor allocation is global and monotonic through `rp2_alloc_ports`, capped by `CONFIG_SERIAL_RP2_NR_UARTS`.

Risks:
- `rp2_load_firmware()` sets `rp->asic_base = card->bar1` before adding ASIC spacing for ports >= 16; correct but easy to misread.
- No hot-unplug-aware minor reclamation; comment explicitly says no support for reclaiming individual card minors.
- `rp2_uart_tx_empty()` relies on FIFO count because documented TXEMPTY bit is unreliable unless TX IRQ is enabled.
- Firmware absence is fatal; device cannot operate in a degraded mode.

Study notes:
- The file’s structure is: register helpers -> UART ops -> interrupt fanout -> card/firmware init -> PCI glue.
- Microcode-controlled software flow control (`RP2_TX_SWFLOW`, `RP2_RX_SWFLOW`) is a notable hardware-specific design choice.
