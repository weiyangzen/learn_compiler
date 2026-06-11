# Research: sources/bpf-next/drivers/hid/hid-sigmamicro.c

Source group: `group-001866-4202dba8d694`
Grouped report: `Docs/researches/groups/group-001866-4202dba8d694_research.md`

## `sources/bpf-next/drivers/hid/hid-sigmamicro.c`
- Purpose: descriptor repair for a SiGma Micro keyboard family by recognizing one full descriptor image and patching one byte.
- Key pieces: static canonical descriptor `sm_0059_rdesc[]` and `sm_report_fixup()` which `memcmp()`s the full descriptor and changes `rdesc[99]` to `0x02`.
- Dependencies/integration: narrow HID quirk driver for one USB ID; otherwise hands off to generic HID/input processing.
- Risks/study notes: full-descriptor equality means even minor firmware drift disables the fix. The fixed byte sits inside the keyboard report block, so reviewing the canned descriptor is the key to understanding what semantic change is intended.
