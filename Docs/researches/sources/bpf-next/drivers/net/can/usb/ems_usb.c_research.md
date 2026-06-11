# Research: sources/bpf-next/drivers/net/can/usb/ems_usb.c

Source group: `group-002361-a2a0c5171c9c`
Grouped report: `Docs/researches/groups/group-002361-a2a0c5171c9c_research.md`

## `sources/bpf-next/drivers/net/can/usb/ems_usb.c`
- Purpose: USB SocketCAN driver for EMS CPC-USB/ARM7 hardware built around an SJA1000-like controller; maps proprietary CPC USB messages to `net_device`/CAN core operations.
- Important symbols/config: CPC message/command IDs (`CPC_MSG_TYPE_*`, `CPC_CMD_TYPE_*`), SJA1000 status/ECC bits, `EMS_USB_ARM7_CLOCK`, queue thresholds `CPC_TX_QUEUE_TRIGGER_LOW/HIGH`, packed wire struct `struct ems_cpc_msg`, and device state container `struct ems_usb`.
- Dependencies: Linux USB core (`urb`, anchors, bulk/int pipes), SocketCAN helpers (`alloc_can_skb`, `alloc_can_err_skb`, `can_put_echo_skb`, `can_bus_off`, `open_candev`), and ethtool timestamp info.
- Integration role: `probe()` allocates a CAN netdev, seeds `active_params` via `init_params_sja1000()`, sends initial controller params, then registers the candev. RX bulk URBs parse one USB packet into multiple CPC messages; TX path builds one CPC CAN message per URB and uses echo indices to complete loopback accounting.
- Risks: message length semantics are subtle (`msg->length` is payload length but `ems_usb_control_cmd()` sets it to `CPC_MSG_HEADER_LEN + 1`, unlike most callers); `ems_usb_read_bulk_callback()` trusts `msg->length` while walking the buffer; open/start error paths can leave partially submitted URBs until later teardown; state handling in `ems_usb_rx_err()` maps non-busoff/non-warning state to `ERROR_ACTIVE` while incrementing `error_passive`, which is worth re-reading.
- Study notes: follow the lifecycle `probe -> ems_usb_open -> ems_usb_start -> RX/TX callbacks -> close/disconnect`; pay attention to `active_params` as the persistent controller-config template reused for mode and bittiming updates.
