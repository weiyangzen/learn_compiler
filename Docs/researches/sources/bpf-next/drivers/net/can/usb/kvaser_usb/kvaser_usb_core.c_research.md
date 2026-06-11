# Research: sources/bpf-next/drivers/net/can/usb/kvaser_usb/kvaser_usb_core.c

Source group: `group-002362-6373b3e46757`
Grouped report: `Docs/researches/groups/group-002362-6373b3e46757_research.md`

## `sources/bpf-next/drivers/net/can/usb/kvaser_usb/kvaser_usb_core.c`
- Purpose: common USB/netdev lifecycle, TX/RX URB management, common bittiming translation, device enumeration, and USB ID dispatch for all Kvaser USB products.
- Important symbols: `kvaser_usb_table` maps many product IDs to `kvaser_usb_driver_info_*` records; `kvaser_usb_probe()` allocates a devlink-backed `struct kvaser_usb`; `kvaser_usb_init_one()` creates one `net_device` per channel and attaches backend ops.
- Data path: synchronous helpers `kvaser_usb_send_cmd()` / `recv_cmd()` handle control-like bulk exchanges; `kvaser_usb_send_cmd_async()` and `kvaser_usb_start_xmit()` manage TX URBs; `kvaser_usb_read_bulk_callback()` hands RX buffers to backend-specific parsers and resubmits URBs.
- Integration role: translates generic CAN bittiming into `struct kvaser_usb_busparams`, validates hardware readback via `dev_get_busparams`/`dev_get_data_busparams`, wires common `net_device_ops`, ethtool hardware timestamp ops, devlink registration, and per-channel devlink ports.
- Resource model: RX URBs use coherent DMA buffers and are initialized lazily by `kvaser_usb_setup_rx_urbs()` when bittiming is set; TX contexts are bounded by firmware-reported `max_tx_urbs` and protected by `tx_contexts_lock`.
- Risks/study notes: open path depends on backend `dev_set_opt_mode()` and `dev_start_chip()` ordering; queue flow control assumes backend TX ACKs will free echo slots; partial initialization cleanup spans devlink, RX URBs, per-channel candevs, and coherent buffers, so error-path auditing is important.
