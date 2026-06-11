# Research: sources/bpf-next/drivers/net/wireless/realtek/rtw88/rtw8822bu.c

Source group: `group-002887-bb2c40123ba0`
Grouped report: `Docs/researches/groups/group-002887-bb2c40123ba0_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/rtw8822bu.c`
- Purpose: USB transport binding for RTL8822BU and many rebadged OEM USB adapters.
- Important symbols/configuration: `rtw_8822bu_id_table` is a large VID:PID whitelist; every entry routes to `&rtw8822b_hw_spec` through `.driver_info`. `rtw8822bu_probe()` is just a pass-through to `rtw_usb_probe()`. `rtw_8822bu_driver` only supplies `.probe` and `.disconnect`.
- Dependencies: Linux USB/module APIs, `main.h`, `usb.h`, and `rtw8822b.h`.
- Integration role: broad device-ID coverage layer for the generic rtw88 USB implementation. This file is where board branding differences are normalized back to one 8822B core.
- Risks and study notes: maintenance risk is concentrated in the ID table. Missing IDs prevent binding; wrong IDs can bind unsupported hardware. There are no per-device quirks despite diverse OEM products, so compatibility assumptions live in the shared USB path.
