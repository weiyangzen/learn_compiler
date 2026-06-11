# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt76x2/usb.c

Source group: `group-002838-130df36fd793`
Grouped report: `Docs/researches/groups/group-002838-130df36fd793_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt76x2/usb.c`
Purpose: USB bus glue for MT76x2U, including device ID matching, probe/remove, suspend/resume, and module registration.

Important symbols/configuration: `mt76x2u_device_table[]` enumerates supported USB IDs; `mt76x2u_probe()` allocates the core device with `mt76_alloc_device`, resets the USB device, initializes MCU/USB plumbing, validates ASIC revision with `is_mt76x2()`, then registers hardware; `drv_ops` wires mt76/mac80211 callbacks used by the core; suspend stops RX and resume restarts RX then reinitializes hardware.

Dependencies: Linux USB core, module firmware metadata, mt76 USB helpers (`mt76u_init`, `mt76u_queues_deinit`), mt76x02 shared station/channel callbacks, and device-specific registration/hardware init in `mt76x2u_*`.

Integration role: entrypoint that binds the USB transport to the generic mt76/mt76x02 logic and hands off to the per-device initialization path.

Risks: `usb_reset_device()` during probe is intrusive; resume does a fairly heavy `mt76x2u_init_hardware()` path; error cleanup must balance `usb_get_dev()` and queued resources correctly.

Study notes: the bus-specific differentiation is narrow here; most functionality is delegated into `usb_init.c`, `usb_main.c`, `usb_mcu.c`, and shared mt76x02 code.
