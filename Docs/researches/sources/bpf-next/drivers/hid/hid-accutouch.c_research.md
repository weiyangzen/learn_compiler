# Research: sources/bpf-next/drivers/hid/hid-accutouch.c

Source group: `group-001856-6145804197f6`
Grouped report: `Docs/researches/groups/group-001856-6145804197f6_research.md`

## `sources/bpf-next/drivers/hid/hid-accutouch.c`
Minimal HID quirk driver for Elo Accutouch touchscreens. Its sole job is to normalize button-page usages into `BTN_TOUCH`.

Important symbols/configuration:
- `accutouch_input_mapping()` checks `(usage->hid & HID_USAGE_PAGE) == HID_UP_BUTTON` and remaps such usages to `EV_KEY/BTN_TOUCH` with `hid_map_usage()`.

Dependencies/integration:
- Relies on generic HID/input handling for everything except touch-button mapping.
- Registers only `.input_mapping`; no custom probe, event, or raw parsing.
- Device scope is a single USB VID/PID entry from `hid-ids.h`.

Risks/study notes:
- All button-page usages collapse to one logical touch button, which is correct only if the device exposes a single touch contact/button semantic.
- No extra validation or device initialization exists here; any descriptor/report oddities outside button mapping are left to generic HID code.
