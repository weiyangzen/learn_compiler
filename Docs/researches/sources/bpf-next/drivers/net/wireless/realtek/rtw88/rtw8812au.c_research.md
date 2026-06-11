# Research: sources/bpf-next/drivers/net/wireless/realtek/rtw88/rtw8812au.c

Source group: `group-002884-5ca8e64d078a`
Grouped report: `Docs/researches/groups/group-002884-5ca8e64d078a_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/rtw8812au.c`

- Purpose: USB bus glue for RTL8812AU devices.
- Important symbols: `rtw_8812au_id_table` maps many Realtek and rebadged USB IDs to the same `rtw8812a_hw_spec`; `rtw_8812au_driver` hooks generic `rtw_usb_probe`/`rtw_usb_disconnect`; `module_usb_driver()` registers the driver.
- Dependencies: Linux USB core, generic `rtw_usb_*` entry points, and the exported 8812A chip spec.
- Integration role: this file is what actually binds physical USB adapters to the 8812A core implementation.
- Risks: matching is intentionally broad (`0xff/0xff/0xff` interface triples), and every listed ID shares identical chip ops despite vendor rebadging; `driver_info` stores a casted pointer, so the USB probe path must interpret it consistently.
- Study notes: no chip logic lives here; it is purely identification and driver registration.
