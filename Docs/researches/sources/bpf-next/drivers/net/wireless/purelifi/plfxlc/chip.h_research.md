# Research: sources/bpf-next/drivers/net/wireless/purelifi/plfxlc/chip.h

Source group: `group-002847-d808875440a5`
Grouped report: `Docs/researches/groups/group-002847-d808875440a5_research.md`

## `sources/bpf-next/drivers/net/wireless/purelifi/plfxlc/chip.h`
- Purpose: public chip-layer definitions for the pureLiFi driver.
- Important symbols: `struct plfxlc_chip`, radio on/off enums, `plfxlc_chip_dev()`, init/release and control prototypes, inline conversions like `plfxlc_usb_to_chip()`.
- Dependencies/integration: shared by `chip.c`, `mac.c`, and `usb.c`; embeds the transport object `struct plfxlc_usb`.
- Risks/study notes: chip state is very small, so most behavioral complexity lives below in USB or above in mac80211 glue.
