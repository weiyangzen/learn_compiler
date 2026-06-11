# Research: sources/bpf-next/drivers/net/wireless/realtek/rtw89/rtw8852cu.c

Source group: `group-002908-42156efdf649`
Grouped report: `Docs/researches/groups/group-002908-42156efdf649_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw89/rtw8852cu.c`
This is the USB transport binding for RTL8852CU. The core symbol is `rtw8852c_usb_info`, which maps MAC register locations plus USB bulk-out endpoint IDs per DMA queue, and `rtw89_8852cu_info` attaches that bus config to `rtw8852c_chip_info`; the USB ID table includes many vendor/product aliases. Integration is via generic `rtw89_usb_probe`/`disconnect`; risk is that endpoint mapping is hardware-specific and a wrong queue-to-endpoint map would break traffic in non-obvious ways.
