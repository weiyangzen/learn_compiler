# Research: sources/bpf-next/drivers/hid/hid-gfrm.c

Source group: `group-001859-39c4a38d3978`
Grouped report: `Docs/researches/groups/group-001859-39c4a38d3978_research.md`

## `sources/bpf-next/drivers/hid/hid-gfrm.c`
Purpose: Google Fiber remote driver handling special key remaps and synthetic Search-key events.

- Important symbols/config: driver distinguishes `GFRM100` vs `GFRM200` via `driver_data`; `GFRM100_SEARCH_KEY_REPORT_ID`/state bytes define a vendor report converted into standard consumer search usage.
- Dependencies: HID input mapping, raw event reinjection via `hid_report_raw_event`, input soft-repeat.
- Integration role: `gfrm_probe()` registers a missing input report ID for GFRM100 so those packets reach `gfrm_raw_event()`. `gfrm_input_mapping()` remaps a couple of consumer usages. `gfrm_input_configured()` enables software autorepeat.
- Risks: raw-event handler returns `-1` for handled/ignored packets, so behavior relies on HID core conventions; only GFRM100 gets special treatment.
- Study notes: useful example of manually registering an undocumented report ID to make raw-event interception possible.
