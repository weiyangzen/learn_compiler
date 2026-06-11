# Research: sources/bpf-next/drivers/mfd/wm8350-core.c

Source group: `group-002298-5c39d5f5ee8e`
Grouped report: `Docs/researches/groups/group-002298-5c39d5f5ee8e_research.md`

## `sources/bpf-next/drivers/mfd/wm8350-core.c`
- Purpose: WM8350-family core MFD support, with regmap wrappers, hardware security lock handling, AUXADC reads, IRQ-assisted ADC completion, silicon identification, and child device registration.
- Important symbols/config: `wm8350_clear_bits()/set_bits()` and read/write/block helpers are exported wrappers over regmap; `wm8350_reg_lock()/unlock()` toggle the hardware security mechanism and `wm8350->unlocked`; `wm8350_read_auxadc()` powers the ADC, configures channel/scale/vref, waits on `auxadc_done`, and returns masked sample data; `wm8350_device_init()` validates IDs/revisions, sets capability limits per silicon, initializes IRQs, requests AUXADC IRQ, runs platform init, unmasks top-level interrupts, and registers child platform devices.
- Dependencies/integration: coordinates with `wm8350-irq.c`, `wm8350-regmap.c`, and child drivers for codec/GPIO/hwmon/power/RTC/watchdog; uses platform data for init hooks and IRQ polarity/base behavior.
- Risks: register lock serialization uses a global `reg_lock_mutex`, so all WM8350 instances share one lock; AUXADC code ignores several write/read error returns and tolerates missing IRQ completion by polling the control bit afterward; child platform-device lifetime/cleanup is not shown here; safety depends on rejecting unknown `mask_rev`/`chip_rev`.
- Study notes: the device-family split is encoded in `mask_rev` plus `chip_rev`, not only the reset ID; WM8350/51/52 capability differences are applied before subdevice registration.
