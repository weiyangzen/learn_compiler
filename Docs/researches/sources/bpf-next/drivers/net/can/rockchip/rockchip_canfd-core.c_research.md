# Research: sources/bpf-next/drivers/net/can/rockchip/rockchip_canfd-core.c

Source group: `group-002358-b5c202b6a183`
Grouped report: `Docs/researches/groups/group-002358-b5c202b6a183_research.md`

## `sources/bpf-next/drivers/net/can/rockchip/rockchip_canfd-core.c`
Purpose: Main Rockchip CAN-FD platform driver implementing probing, lifecycle, runtime PM, controller state/error handling, IRQ dispatch, and bittiming programming.

Important symbols/configuration:
- `rkcanfd_devtype_data_*` describe supported RK3568 variants and errata quirk bitmaps.
- `rkcanfd_bittiming_const` and `rkcanfd_data_bittiming_const` double the documented BRP values to account for controller clocking formula.
- `rkcanfd_chip_start()/stop()` encapsulate hardware init/reset/interrupt mask programming.
- `rkcanfd_get_berr_counter_corrected()` maintains software-corrected error counters because hardware can transiently report both as zero.
- IRQ flow: `rkcanfd_irq()` acks first, then dispatches RX, error, state, and FIFO overflow handling; RX completion is finished through CAN RX offload.

Dependencies:
- SocketCAN FD support, CAN RX offload, runtime PM, bulk clocks, reset controller, OF match data.
- Other local objects: RX/TX/timestamp/ethtool helpers via the shared header.

Integration role:
- `probe()` allocates the netdev/private state, maps resources, resolves quirks, registers offload, and registers the CAN device.
- `open()/stop()` bridge network lifecycle to PM and hardware start/stop.
- Error paths queue error skbs through RX offload, preserving timestamps.

Risks:
- Many quirks are not just annotations; logic depends on them for correctness, especially errata 5, 6, 12, and CAN-FD-broken gating.
- `rkcanfd_set_bittiming()` auto-computes TDC offset from clock/bitrate; this is heuristic rather than board-calibrated.
- RX and TX completion semantics are entangled with self-reception (`RXSTX_MODE`) to work around erratum 6.
- The IRQ handler logs unexpected interrupt bits but otherwise continues; latent unsupported interrupt causes may be easy to miss.

Study notes:
- Read `rockchip_canfd.h` first, then this file, then `-rx.c` and `-tx.c`.
- The driver is heavily errata-driven; comments are part of the implementation contract.
