# Research: sources/bpf-next/drivers/net/wireless/realtek/rtw88/usb.h

Source group: `group-002888-9f1f16b515c0`
Grouped report: `Docs/researches/groups/group-002888-9f1f16b515c0_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/usb.h`
- Purpose: USB transport constants, private structs, and exported entry points.
- Important symbols: vendor/control constants, RX/TX buffer sizes, endpoint limits, `struct rx_usb_ctrl_block`, `struct rtw_usb_tx_data`, `struct rtw_usb`, and `rtw_usb_get_tx_data()`.
- Dependencies: URB/SKB/workqueue/mac80211 types and core `struct rtw_dev`.
- Integration role: shared ABI between the USB transport implementation and generic TX-report bookkeeping.
- Risks/study notes: `TX_DESC_QSEL_MAX` bounds `qsel_to_ep`; mismatched queue-select values from caller code would surface as `-EINVAL`.
