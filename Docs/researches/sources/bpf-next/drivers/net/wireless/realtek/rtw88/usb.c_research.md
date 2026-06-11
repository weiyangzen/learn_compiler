# Research: sources/bpf-next/drivers/net/wireless/realtek/rtw88/usb.c

Source group: `group-002888-9f1f16b515c0`
Grouped report: `Docs/researches/groups/group-002888-9f1f16b515c0_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/usb.c`
- Purpose: USB HCI implementation for rtw88, including control-register access, firmware page download, endpoint parsing, TX aggregation, RX URB management, optional USB2-to-USB3 mode switching, and transport lifecycle.
- Important symbols: module parameter `switch_usb_mode`, control-access helpers `rtw_usb_read/write*`, firmware downloader `rtw_usb_write_firmware_page`, endpoint mapper `rtw_usb_parse`, TX aggregation path `rtw_usb_tx_agg_skb`, RX pipeline (`rtw_usb_read_port_complete`, `rtw_usb_rx_handler`, resubmit logic), USB3 mode switching helpers, and exported `rtw_usb_probe/disconnect`.
- Dependencies: Linux USB core, URBs, workqueues/SKB queues, common TX/RX helpers, chip-specific endpoint queue mapping through `rqpn_table`, and PHY/interface parameter tables from chip info.
- Integration role: transport backend for USB Realtek chips such as 8822CU and older xxA devices; it translates generic HCI ops into USB control/bulk traffic.
- Risks: TX code does not check the return value of `rtw_usb_write_port()` in the aggregated path before returning success; USB3 switching intentionally causes disconnect/re-enumeration and is gated by efuse/module parameter/chip family. RX path must parse multiple packets packed into one bulk buffer.
- Study notes: understand the distinction between control-path register I/O and bulk data-path TX/RX. The endpoint mapping derived from `rqpn_table` is central to queue behavior.
