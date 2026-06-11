# Research: sources/bpf-next/drivers/net/wireless/realtek/rtw88/rtw8821cu.c

Source group: `group-002886-6967b9853116`
Grouped report: `Docs/researches/groups/group-002886-6967b9853116_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/rtw8821cu.c`
Purpose: USB transport binding for RTW8821CU-class devices.

Important symbols/configuration:
- `rtw_8821cu_id_table` enumerates many USB IDs, including Realtek IDs and OEM-branded variants (`D-Link`, `Edimax`, `Mercusys` comments).
- Every entry sets `.driver_info = (kernel_ulong_t)&rtw8821c_hw_spec`.
- Local probe wrapper `rtw_8821cu_probe()` simply forwards to `rtw_usb_probe(...)`.
- `rtw_8821cu_driver` supplies `.probe` and `.disconnect = rtw_usb_disconnect`.

Dependencies:
- Includes Linux USB/module headers, `main.h`, `rtw8821c.h`, `usb.h`.
- Depends on common USB transport logic and the shared 8821C hardware spec.

Integration role:
- Binds a broader OEM USB ID surface to the same 8821C core.
- The small local probe wrapper leaves room for USB-specific pre/post handling, though none is added here.

Risks:
- USB ID tables are easy to regress; missing an OEM ID means no autoload/bind for that device.
- Broad vendor matching increases the cost of wrong-ID mistakes.
- Unlike PCI/SDIO, there is no PM/shutdown hook here in the visible code, so suspend/resume behavior must come from common USB paths if supported.

Study notes:
- The file mostly documents which retail dongles reuse 8821C silicon.
- Compare device IDs against bug reports first when triaging “device not detected” issues.
