# Research: sources/bpf-next/drivers/net/wireless/realtek/rtw89/rtw8852bu.c

Source group: `group-002905-a6ff3f0af1b2`
Grouped report: `Docs/researches/groups/group-002905-a6ff3f0af1b2_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw89/rtw8852bu.c`
- Purpose: USB transport wrapper for RTL8852BU, mapping generic USB core logic onto `rtw8852b_chip_info`.
- Important symbols/configuration: `rtw8852b_usb_info` provides USB register offsets, `rx_agg_alignment = 8`, and DMA-to-bulkout endpoint mapping; `rtw89_8852bu_info` selects `.chip = &rtw8852b_chip_info`; the USB ID table contains many vendor/product pairs for rebadged devices.
- Dependencies: Linux USB/module APIs plus `rtw8852b.h`, `reg.h`, `usb.h`; runtime is delegated to `rtw89_usb_probe` and `rtw89_usb_disconnect`.
- Integration role: bus-specific module front-end for USB-attached 8852B hardware.
- Risks: endpoint/DMA mapping is fixed in the static table, so device-specific divergence would be hard to absorb here. No visible per-device quirk table exists despite the broad ID list.
- Study notes: compared with the PCI wrappers, this file is thinner; almost all behavior is in common USB code and shared 8852B chip logic.
