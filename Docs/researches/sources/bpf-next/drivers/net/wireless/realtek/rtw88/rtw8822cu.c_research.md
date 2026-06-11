# Research: sources/bpf-next/drivers/net/wireless/realtek/rtw88/rtw8822cu.c

Source group: `group-002888-9f1f16b515c0`
Grouped report: `Docs/researches/groups/group-002888-9f1f16b515c0_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/rtw8822cu.c`
- Purpose: USB module wrapper for RTL8822CU-class USB IDs, including a few rebadged vendors.
- Important symbols: `rtw_8822cu_id_table` lists several Realtek VID/PID pairs plus Linksys `0x13b1:0x0043` and D-Link `0x2001:0x3329`; all point to `&rtw8822c_hw_spec`.
- Dependencies: Linux USB/module APIs, common USB transport (`usb.h`), shared main state, and RTL8822C chip spec.
- Integration role: feeds the common USB probe path through a trivial local `rtw8822cu_probe()` wrapper.
- Risks/study notes: interface match is `0xff/0xff/0xff`; broad matching increases dependence on the ID table being correct for vendor rebrands.
