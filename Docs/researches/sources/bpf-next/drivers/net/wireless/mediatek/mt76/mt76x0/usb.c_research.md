# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt76x0/usb.c

Source group: `group-002837-ced114462dae`
Grouped report: `Docs/researches/groups/group-002837-ced114462dae_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt76x0/usb.c`
Purpose: USB probe/lifecycle glue for MT76x0U devices, including the device ID table, `ieee80211_ops`, USB suspend/resume, and hardware bring-up/teardown. Important symbols: `mt76x0_device_table`, `mt76x0u_probe`, `mt76x0u_init_hardware`, `mt76x0u_start/stop`, `mt76x0_driver`; the Archer T1U quirk uses `driver_info` to set `dev->no_2ghz`. Dependencies/integration: binds Linux USB core to common mt76x0/mt76x02/mt76 USB helpers, allocates queues, starts MCU firmware, initializes beacon config, and registers with mac80211. Risks/study notes: init and cleanup paths are stateful and asymmetric, DMA stop is polled with warnings only, hot-reboot handling depends on powering HW off before MCU init, and resume failure falls back to full cleanup.
