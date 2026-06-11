# Research: sources/bpf-next/drivers/net/wireless/realtek/rtw89/rtw8851bu.c

Source group: `group-002901-a46e95381aea`
Grouped report: `Docs/researches/groups/group-002901-a46e95381aea_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw89/rtw8851bu.c`
- Purpose: USB transport glue for RTL8851BU devices, analogous to the PCI file but for the USB HCI path.
- Important configuration: `rtw8851b_usb_info` maps USB register addresses and bulk-out endpoint IDs for each DMA queue; `rx_agg_alignment = 8` is the visible RX aggregation constraint.
- Important symbols: `rtw89_8851bu_info`, `rtw_8851bu_id_table`, `rtw_8851bu_driver`.
- Dependencies: Linux USB/module APIs plus `rtw8851b.h`, `reg.h`, and `usb.h`; depends on generic `rtw89_usb_probe` / `rtw89_usb_disconnect`.
- Integration role: exposes supported USB IDs, including Realtek and rebadged vendor IDs, and connects them to shared 8851B chip logic through `driver_info`.
- Risks: endpoint-to-DMA mapping is critical and entirely declarative here; a bad mapping would misroute traffic without any local safeguards.
- Study notes: notable because copyright starts in 2025 and the ID table includes multiple OEM dongles; functionality still delegates almost everything to common USB/chip layers.
