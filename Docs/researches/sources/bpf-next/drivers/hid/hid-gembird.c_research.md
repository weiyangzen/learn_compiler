# Research: sources/bpf-next/drivers/hid/hid-gembird.c

Source group: `group-001859-39c4a38d3978`
Grouped report: `Docs/researches/groups/group-001859-39c4a38d3978_research.md`

## `sources/bpf-next/drivers/hid/hid-gembird.c`
Purpose: report-descriptor fixup for a Gembird joypad whose HID descriptor mislabels axes.

- Important symbols/config: `gembird_jpd_faulty_rdesc` and `gembird_jpd_fixed_rdesc` describe the faulty segment and replacement; `GEMBIRD_START_FAULTY_RDESC` pins the offset where the patch is expected.
- Dependencies: HID `report_fixup`, device-managed allocation, `memcmp`/`memcpy`.
- Integration role: `gembird_report_fixup()` detects the exact broken descriptor fragment, allocates a larger descriptor, preserves prefix data, substitutes the fixed fragment, and updates `*rsize`.
- Risks: fixup is offset- and byte-pattern-specific; near-matching firmware variants will bypass the patch.
- Study notes: shows the common HID driver pattern of surgical descriptor replacement instead of custom event handling.
