# Research: sources/bpf-next/drivers/net/wireless/realtek/rtw88/rtw8821au.c

Source group: `group-002885-da1070ac1a75`
Grouped report: `Docs/researches/groups/group-002885-da1070ac1a75_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/rtw8821au.c`
- Purpose: USB transport wrapper for RTL8821A/8811A.
- Important symbols: `rtw_8821au_id_table[]` lists many Realtek and OEM USB IDs, each storing `&rtw8821a_hw_spec`; `rtw_8821au_driver` uses generic `rtw_usb_probe` and `rtw_usb_disconnect`.
- Dependencies: Linux USB/module APIs plus local `main.h`, `rtw8821a.h`, and `usb.h`.
- Integration role: enumerates supported USB dongles and routes them into the common 8821A chip implementation.
- Risks: functionality depends on the correctness/completeness of the VID:PID list; there is no per-device quirk handling in this file.
- Study notes: structurally identical to `rtw8814au.c`; the value here is the ID coverage and the chip spec pointer.
