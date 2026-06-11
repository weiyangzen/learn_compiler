# Research: sources/bpf-next/drivers/platform/x86/lenovo/yoga-tab2-pro-1380-fastcharger.c

Source group: `group-003090-eee103824d27`
Grouped report: `Docs/researches/groups/group-003090-eee103824d27_research.md`

## `sources/bpf-next/drivers/platform/x86/lenovo/yoga-tab2-pro-1380-fastcharger.c`
- Purpose: Supports the proprietary 12V fast-charge handshake on Lenovo Yoga Tablet 2 Pro 1380 devices.
- Important symbols: platform and serdev names, extcon name, retry/delay constants, `struct yt2_1380_fc`, `yt2_1380_fc_worker()`.
- Dependencies/integration: Combines platform-device bootstrap, manual serdev creation/binding, extcon charger-state notifications, pinctrl state switching, GPIO pin driving, and UART writes.
- Behavior details: On charger events, a worker retries a sequence: switch USB data pins to UART, verify DCP charger, send `"SC"` over UART, switch pins to GPIO-high, wait for voltage transition, then confirm `EXTCON_CHG_USB_FAST`.
- Risks: The flow is highly timing-sensitive and hardware-specific. Manual `device_driver_attach()` is unusual and depends on init ordering. Failed retries leave the system in UART mode only after explicit cleanup.
- Study notes: This is effectively a board bring-up/quirk driver rather than a generic power-supply driver.
