# Research: sources/bpf-next/drivers/net/can/flexcan/flexcan-core.c

Source group: `group-002356-ec1278cee5dc`
Grouped report: `Docs/researches/groups/group-002356-ec1278cee5dc_research.md`

## `sources/bpf-next/drivers/net/can/flexcan/flexcan-core.c`
- Purpose: main SocketCAN platform driver for NXP/Freescale FlexCAN IP. It defines the MMIO register model, SoC-specific quirk tables, device probe/open/close/suspend flows, RX/TX paths, error handling, and CAN/CAN-FD bit-timing programming.
- Important symbols/configuration: `struct flexcan_regs` maps the full register block including classic and FD regions; `struct flexcan_mb` models message buffers; quirked `flexcan_devtype_data` instances select behavior per compatible; `flexcan_bittiming_const`, `flexcan_fd_bittiming_const`, and `flexcan_fd_data_bittiming_const` describe timing limits exposed to the CAN core.
- Dependencies: heavy use of the Linux CAN core (`alloc_candev`, `open_candev`, `can_rx_offload_*`, `can_bus_off`, `can_change_state`), runtime PM, IRQ, clocks, regulators/PHYs, DT matching, SCFW/SCMI/`regmap` stop-mode plumbing, and helpers/macros from `flexcan.h`.
- Integration role: `flexcan_probe()` binds platform/OF devices, selects endianness handlers, validates quirk combinations, registers the CAN netdev, and enables optional wakeup support. `flexcan_open()/close()` manage RX offload, transceiver power, IRQ registration, chip start/stop, and queue state.
- RX/TX path: TX is single-mailbox based via `flexcan_start_xmit()` with echo skb support and erratum handling for reserved MB writes. RX uses either hardware FIFO or mailbox mode through `can_rx_offload`, with `flexcan_mailbox_read()` decoding classic or FD frames and `flexcan_irq()` multiplexing RX, TX-complete, ESR-based state changes, and bus errors.
- Risks: behavior is highly quirk-driven, so wrong match data can silently break RX mode, FD, ECC, or stop-mode sequencing; several flows rely on polling for hardware ack bits with tight timeouts; state/error interrupt logic is subtle because some IP variants lack warning/passive IRQ wiring and the driver dynamically toggles error IRQ enablement to compensate.
- Study notes: trace `FLEXCAN_QUIRK_USE_RX_MAILBOX` and `FLEXCAN_QUIRK_SUPPORT_FD` first, because they change buffer sizing, interrupt masks, and register programming; the `register_flexcandev()` preflight FIFO-enable check is also important because it rejects unsupported/older cores early.
