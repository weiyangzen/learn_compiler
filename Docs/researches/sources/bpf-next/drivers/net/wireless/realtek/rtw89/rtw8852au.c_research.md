# Research: sources/bpf-next/drivers/net/wireless/realtek/rtw89/rtw8852au.c

Source group: `group-002903-7e726c574696`
Grouped report: `Docs/researches/groups/group-002903-7e726c574696_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw89/rtw8852au.c`
- Purpose: USB transport binding for RTL8852A.
- Important symbols/configuration: `rtw8852a_usb_info` provides USB register addresses, RX aggregation alignment, and per-DMA-queue bulk-out endpoint IDs; `rtw89_8852au_info` binds the shared `rtw8852a_chip_info`; `rtw_8852au_id_table` lists many vendor/product matches.
- Dependencies: Linux USB/module APIs plus `rtw8852a.h`, `reg.h`, and `usb.h`; probing is delegated to `rtw89_usb_probe` and `rtw89_usb_disconnect`.
- Integration role: transport shim that lets the same 8852A chip logic run over USB instead of PCIe.
- Risks: endpoint mapping is fixed in code and must match firmware/HW queue expectations. The large ID table increases maintenance burden and can hide product-specific quirks because `.variant` and `.quirks` are `NULL`.
- Study notes: compare `bulkout_id[]` against DMA channel enums to understand how TX queues are routed on USB.
