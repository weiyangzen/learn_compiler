# Research: sources/bpf-next/drivers/hid/hid-keytouch.c

Source group: `group-001860-eb86d6ddcf71`
Grouped report: `Docs/researches/groups/group-001860-eb86d6ddcf71_research.md`

## `sources/bpf-next/drivers/hid/hid-keytouch.c`
- Purpose: replaces a broken report descriptor for a specific Keytouch IEC keyboard with a baked-in standard keyboard descriptor.
- Important symbols: `keytouch_fixed_rdesc[]` is the replacement descriptor; `keytouch_report_fixup()` always logs and substitutes it, updating `*rsize`.
- Dependencies: HID report-fixup hook and generic HID keyboard parsing afterward.
- Integration role: makes an otherwise non-compliant device parsable by the normal HID/input stack.
- Risks: total descriptor replacement assumes the device matches this exact layout; any hidden reports or non-keyboard features in the original descriptor are discarded.
