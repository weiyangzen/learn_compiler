# Research: sources/bpf-next/drivers/watchdog/omap_wdt.h

Source group: `group-003515-450f3ebdba82`
Grouped report: `Docs/researches/groups/group-003515-450f3ebdba82_research.md`

## `sources/bpf-next/drivers/watchdog/omap_wdt.h`
Register and conversion macro header for the OMAP watchdog: register offsets, timeout bounds, prescaler constant `PTV`, and conversion helpers `GET_WLDR_VAL()` / `GET_WCCR_SECS()`. Its integration role is to encode the 32 KHz up-counter model consumed by `omap_wdt.c`. Study note: the header makes clear that the driver uses a load-value inversion scheme rather than programming seconds directly.
