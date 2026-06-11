# Research: sources/bpf-next/drivers/hid/hid-monterey.c

Source group: `group-001863-a91825a87fa8`
Grouped report: `Docs/researches/groups/group-001863-a91825a87fa8_research.md`

## `sources/bpf-next/drivers/hid/hid-monterey.c`
- Purpose: small quirk driver for a Monterey/Genius keyboard with a malformed report descriptor and a few nonstandard consumer usages.
- Important symbols: `mr_report_fixup()` changes a descriptor usage page byte, and `mr_input_mapping()` maps specific consumer usages to application-launch/stop keys.
- Dependencies: HID core input-mapping and descriptor-fixup hooks only.
- Integration role: leaves most behavior to generic HID input, intervening only for one device ID.
- Risks: descriptor repair is a hardcoded byte-offset patch (`rdesc[29:30]`), so it is fragile to firmware variation.
- Study notes: this is representative of low-complexity HID quirk drivers where the main logic is in descriptor normalization, not event handling.
