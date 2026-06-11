# Research: sources/bpf-next/drivers/net/wireless/realtek/rtw88/rtw8814au.c

Source group: `group-002885-da1070ac1a75`
Grouped report: `Docs/researches/groups/group-002885-da1070ac1a75_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/rtw8814au.c`
- Purpose: USB transport wrapper for RTL8814A.
- Important symbols: `rtw_8814au_id_table[]` enumerates many OEM VID:PID pairs, all mapped to `&rtw8814a_hw_spec`; `rtw_8814au_driver` uses generic `rtw_usb_probe`/`rtw_usb_disconnect`.
- Dependencies: Linux USB/module APIs plus local `main.h`, `rtw8814a.h`, and `usb.h`.
- Integration role: broad device-ID alias layer for USB dongles using the same 8814A chip implementation.
- Risks: matching uses `USB_DEVICE_AND_INTERFACE_INFO(..., 0xff, 0xff, 0xff)`, so correctness depends on device IDs rather than class filtering; missing OEM IDs are the likely maintenance path.
- Study notes: compare with `rtw8821au.c`; these bus wrappers follow the same pattern and are mostly about ID coverage.
