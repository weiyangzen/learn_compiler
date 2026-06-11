# Research: sources/bpf-next/drivers/media/usb/ttusb-budget/Kconfig

Source group: `group-002268-cdcea3e6eaa5`
Grouped report: `Docs/researches/groups/group-002268-cdcea3e6eaa5_research.md`

## `sources/bpf-next/drivers/media/usb/ttusb-budget/Kconfig`
- Purpose: build option for Technotrend/Hauppauge Nova-USB “budget” DVB adapters.
- Configuration: `config DVB_TTUSB_BUDGET` is `tristate`, depends on `DVB_CORE && USB && I2C && PCI`, and auto-selects a broad set of frontend/LNB drivers when `MEDIA_SUBDRV_AUTOSELECT` is enabled.
- Integration role: enables a USB DVB transport driver that relies on external demod/tuner frontend modules.
