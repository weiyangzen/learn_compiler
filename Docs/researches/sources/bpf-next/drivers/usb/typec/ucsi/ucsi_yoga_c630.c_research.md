# Research: sources/bpf-next/drivers/usb/typec/ucsi/ucsi_yoga_c630.c

Source group: `group-003466-0a7c709ecda3`
Grouped report: `Docs/researches/groups/group-003466-0a7c709ecda3_research.md`

## `sources/bpf-next/drivers/usb/typec/ucsi/ucsi_yoga_c630.c`
- Purpose: Lenovo Yoga C630 EC-backed UCSI driver with vendor quirks for alternate mode reporting and right-port DP/HPD handling.
- Important symbols: `struct yoga_c630_ucsi` stores EC/UCSI/notifier/bridge/version; `yoga_c630_ucsi_sync_control()` fakes or suppresses broken altmode responses; `yoga_c630_ucsi_read_port0_status()` decodes a Lenovo EC mux register and updates orientation/HPD state.
- Dependencies: Lenovo EC platform API, generic UCSI core, DRM DP HPD bridge, Type-C DP definitions, auxiliary bus, child fwnodes with `"reg"`.
- Integration role: the driver provides standard EC-backed UCSI access but patches EC behavior: it fakes DP altmode for connector 1, ignores bogus connector 2 altmodes, and corrects `GET_CURRENT_CAM` off-by-one results.
- Risks: connector numbering assumptions are hardcoded around two ports and DP only on port 0; altmode sanitation deliberately hides EC output, so regressions may be masked; bridge notification is tied to EC USB/HPD events, not pure UCSI connector status.
- Study notes: `update_altmodes()` trims repeated SOP altmodes in-place; only connector 1 is marked orientation-aware.
