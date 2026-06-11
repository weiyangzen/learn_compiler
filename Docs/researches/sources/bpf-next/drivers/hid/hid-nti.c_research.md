# Research: sources/bpf-next/drivers/hid/hid-nti.c

Source group: `group-001863-a91825a87fa8`
Grouped report: `Docs/researches/groups/group-001863-a91825a87fa8_research.md`

## `sources/bpf-next/drivers/hid/hid-nti.c`
- Purpose: descriptor-fixup driver for the NTI USB-SUN adapter used with legacy Sun keyboards.
- Important symbols: `nti_usbsun_report_fixup()` patches two logical-maximum bytes from `0x65` to `0xe7`.
- Dependencies: HID descriptor-fixup hook only.
- Integration role: matches one USB VID/PID and otherwise leaves input behavior to generic HID handling.
- Risks: purely byte-offset-based fixup, so it is only safe for the expected descriptor shape/size.
- Study notes: another very small HID quirk driver; the whole point is correcting a malformed descriptor early enough that generic keyboard handling works.
