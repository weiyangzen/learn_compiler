# Research: sources/bpf-next/drivers/net/can/ifi_canfd/ifi_canfd.c

Source group: `group-002356-ec1278cee5dc`
Grouped report: `Docs/researches/groups/group-002356-ec1278cee5dc_research.md`

## `sources/bpf-next/drivers/net/can/ifi_canfd/ifi_canfd.c`
- Purpose: SocketCAN platform driver for the IFI CANFD controller, covering register definitions, classic/FD RX/TX, state/error handling, filter setup, NAPI polling, and controller start/stop.
- Important symbols/configuration: the file defines a dense register ABI (`IFI_CANFD_*` offsets/bits), `struct ifi_canfd_priv`, one shared bit-timing constant reused for arbitration and data phases, and a fixed three-filter setup in `ifi_canfd_set_filters()` that accepts standard, extended, and CAN-FD traffic.
- Dependencies: Linux CAN core, NAPI, platform/OF APIs, ethtool timestamp info, and MMIO via `readl/writel`.
- Integration role: `ifi_canfd_plat_probe()` verifies IP identity/revision, allocates/registers a CAN netdev, reads the controller’s advertised CAN clock from hardware, enables FD capabilities, and binds NAPI/IRQ/netdev ops.
- RX/TX/error flow: RX is FIFO-based and drained in NAPI via `ifi_canfd_do_rx_poll()`/`ifi_canfd_read_fifo()`; TX uses a single echo slot and wakes the queue on TX FIFO interrupts; `ifi_canfd_handle_state_errors()`, `ifi_canfd_handle_lost_msg()`, and `ifi_canfd_handle_lec_err()` translate hardware flags into CAN state/error frames.
- Risks: only one TX echo slot is allocated (`alloc_candev(..., 1)`), so the driver assumes hardware serializes TX completions tightly; ID packing/unpacking for extended frames is nontrivial because standard and extended portions are swapped in hardware registers; error-counter interrupt enable uses `IFI_CANFD_INTERRUPT_ERROR_COUNTER` in `ifi_canfd_irq_enable()`, which stands out because the function otherwise writes IRQ mask bits.
- Study notes: start with `ifi_canfd_start()` and `ifi_canfd_isr()/ifi_canfd_poll()` to understand the lifecycle; the register naming makes the hardware contract readable despite the large constant block.
