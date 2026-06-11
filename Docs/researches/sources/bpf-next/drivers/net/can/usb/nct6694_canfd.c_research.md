# Research: sources/bpf-next/drivers/net/can/usb/nct6694_canfd.c

Source group: `group-002362-6373b3e46757`
Grouped report: `Docs/researches/groups/group-002362-6373b3e46757_research.md`

## `sources/bpf-next/drivers/net/can/usb/nct6694_canfd.c`
- Purpose: platform-side CAN FD driver for the Nuvoton NCT6694 USB-connected controller, built on the `nct6694` MFD/message transport rather than raw USB URBs.
- Important protocol surface: NCT6694 messages are addressed by `{mod, cmd, sel, len}` headers; packed payloads include `nct6694_canfd_setting`, `information`, `event`, and `frame`. TX/RX frames carry controller-local flags for EFF/RTR/FD/BRS/ERR.
- Important symbols: `nct6694_canfd_start()` programs nominal/data bittiming directly into NBTP/DBTP bitfields; `nct6694_canfd_irq()` polls event status via threaded IRQ and dispatches RX, overflow, state-change, bus-error, and TX-complete handling; `nct6694_canfd_tx_work()` serializes the single queued echo SKB into a controller frame.
- Integration role: probe allocates one `net_device` per mapped CAN port from the parent `nct6694` device, obtains an IRQ via `irqdomain`, reads CAN clock dynamically, sets static FD ctrlmode, and uses `can_rx_offload_add_manual()` for threaded RX completion.
- State/error model: maintains `bec` from event records, derives CAN state from counters, raises SocketCAN error frames for overflow and bus/protocol errors, and falls back to listen-only mode on stop because the hardware cannot truly stop the controller.
- Risks/study notes: only one TX echo slot exists, so queueing is serialized through an ordered workqueue; `status` argument to `nct6694_canfd_handle_state_change()` is currently only used as a trigger while actual state comes from counters, which is worth checking against hardware semantics; stop path rewrites controller mode rather than disabling hardware.
