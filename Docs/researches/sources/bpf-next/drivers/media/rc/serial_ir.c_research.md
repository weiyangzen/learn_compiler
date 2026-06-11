# Research: sources/bpf-next/drivers/media/rc/serial_ir.c

Source group: `group-002233-ed6df311584e`
Grouped report: `Docs/researches/groups/group-002233-ed6df311584e_research.md`

## `sources/bpf-next/drivers/media/rc/serial_ir.c`
- Purpose: platform/serial-port IR receiver/transmitter driver that samples modem-status changes or drives UART pins for several discrete hardware designs.
- Important symbols: `struct serial_ir_hw` hardware descriptor table, hardware types (`IR_HOMEBREW`, `IR_IRDEO`, `IR_ANIMAX`, `IR_IGOR`), global module params (`type`, `io`, `irq`, `iommap`, `ioshift`, `softcarrier`, `sense`, `txsense`), and singleton `struct serial_ir`.
- Receive path: UART modem-status IRQs are handled in `serial_ir_irq_handler()`, edge intervals are measured with `ktime_get()`, converted to microseconds, fed through `frbwrite()` noise filtering/merging, and pushed into `ir_raw_event_store_with_filter()`. A timer injects timeout events.
- Transmit path: `serial_ir_tx()` walks pulse/space arrays using hardware-specific `send_pulse`/`send_space`; homebrew/Igor can generate a software carrier, while IRdeo writes encoded bytes to UART TX.
- Integration role: probe allocates `RC_DRIVER_IR_RAW`, conditionally exposes TX/carrier/duty callbacks depending on hardware variant, requests I/O region and IRQ, initializes UART registers, auto-detects signal polarity if requested, and registers with `rc-core`.
- Dependencies: UART register programming, platform device wrapper, raw-event APIs, and optional `CONFIG_IR_SERIAL_TRANSMITTER`.
- Risks: uses global singleton state and module parameters, so only one active device/configuration is supported; timing and IRQ behavior are hardware-dependent; `sinp`/`soutp` still use port I/O even when `iommap` is non-zero, despite comments describing memory-mapped access.
- Study notes: read `hardware[]` first to see how each hardware flavor changes pins and TX capabilities, then follow `serial_ir_irq_handler()` for the receive model.
