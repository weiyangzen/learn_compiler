# Research: sources/bpf-next/drivers/rtc/rtc-moxart.c

Source group: `group-003146-5d99e4037694`
Grouped report: `Docs/researches/groups/group-003146-5d99e4037694_research.md`

## `sources/bpf-next/drivers/rtc/rtc-moxart.c`
- Purpose: GPIO bit-banged RTC driver for MOXART/Moxa ART hardware; exposes only `read_time`/`set_time`.
- Important symbols: `struct moxart_rtc`, GPIO register command constants like `GPIO_RTC_*`, `moxart_rtc_{read,write}_register()`, `day_of_year[]`, `moxart_rtc_ops`.
- Dependencies/integration: platform driver matched by `compatible = "moxa,moxart-rtc"`; depends on three GPIO descriptors (`rtc-data`, `rtc-sclk`, `rtc-reset`) and the RTC class device API.
- Risks: no explicit range validation on `tm_year`; bit-banging disables local IRQs and spins under `rtc_lock`; leap-year handling for `tm_yday` is incomplete for years like 2000 because the `% 400` case is not handled.
- Study notes: register protocol is LSB-first over GPIO; reads switch the data GPIO between output/input mid-transaction; write protection is explicitly disabled/enabled around time updates.
