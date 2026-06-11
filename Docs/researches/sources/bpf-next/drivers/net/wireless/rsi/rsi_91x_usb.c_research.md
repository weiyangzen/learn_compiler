# Research: sources/bpf-next/drivers/net/wireless/rsi/rsi_91x_usb.c

Source group: `group-002910-b4b517340f8a`
Grouped report: `Docs/researches/groups/group-002910-b4b517340f8a_research.md`

## `sources/bpf-next/drivers/net/wireless/rsi/rsi_91x_usb.c`
- Purpose: USB transport driver: endpoint discovery, control/bulk transfers, URB submission, reset, probe/remove, and minimal PM stubs.
- Important symbols/config: module param `dev_oper_mode`, `rsi_usb_card_write()`, register read/write helpers, URB callbacks `rsi_rx_done_handler()` / `rsi_rx_urb_submit()`, `rsi_init_usb_interface()`, `rsi_probe()`, `rsi_disconnect()`, `usb_host_intf_ops`.
- Integration role: analogous to the SDIO file, but using USB control messages for register access and bulk endpoints for packet data. It initializes transport state, then relies on common core init and the RX thread in `rsi_91x_usb_ops.c`.
- Dependencies: USB core APIs, common init/deinit, `rsi_hal_device_init()`, and bus-neutral `rsi_read_pkt()` parsing.
- Risks: RX completion resubmits URBs immediately and queues SKBs into a bounded software queue; overload drops packets. PM is effectively unimplemented (`-ENOSYS`), so runtime suspend/resume support is incomplete in this file.
- Study notes: compare with SDIO transport to separate bus mechanics from shared driver logic. `rsi_probe()` also conditionally skips firmware load if a firmware-status register says it is already running.
