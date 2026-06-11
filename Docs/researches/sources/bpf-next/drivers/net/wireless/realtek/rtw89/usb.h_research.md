# Research: sources/bpf-next/drivers/net/wireless/realtek/rtw89/usb.h

Source group: `group-002909-46c8a525ece0`
Grouped report: `Docs/researches/groups/group-002909-46c8a525ece0_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw89/usb.h`
- Purpose: USB-private definitions for the `rtw89` USB transport.
- Important symbols/configuration: vendor request codes, RX/TX queue sizing constants, USB RX aggregation register offsets/masks, `RTW89_USB_MAX_TX_URBS_PER_CH`, and structs `rtw89_usb_info`, `rtw89_usb_rx_ctrl_block`, `rtw89_usb_tx_ctrl_block`, `rtw89_usb`.
- ABI/tooling relevance: `rtw89_usb_info` is the per-chip register/endpoint mapping contract consumed by `usb.c`; `bulkout_id[RTW89_DMA_CH_NUM]` ties DMA channels to physical USB endpoints.
- Dependencies: includes `txrx.h` for channel counts and descriptor-channel enums.
- Integration role: provides the private HCI state layout stored in `rtwdev->priv` and the chip-specific knobs used by probe/init paths.
- Risks: queue counts, endpoint maxima, and alignment constants directly affect memory use and receive parsing behavior.
- Study notes: `rtw89_usb_priv()` is the standard accessor; this header defines the shape of the entire USB backend state machine.
