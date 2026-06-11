# Research: sources/bpf-next/drivers/macintosh/adbhid.c

Source group: `group-002068-3fe36ad6bad3`
Grouped report: `Docs/researches/groups/group-002068-3fe36ad6bad3_research.md`

## `sources/bpf-next/drivers/macintosh/adbhid.c`
- Purpose: Input-layer frontend for ADB keyboards, mice, trackpads, and button devices, with many device-specific quirks and initialization sequences.
- Important symbols/config: `adb_to_linux_keycodes[]`, `struct adbhid`, per-device flags for Fn/capslock/power translation, `adbhid_probe()`, mouse init helpers (`init_trackpad()`, `init_microspeed()`, etc.).
- Dependencies/integration: registers handlers with the ADB core, creates `input_dev` instances, optionally talks to PMAC backlight APIs, and manages keyboard LEDs via ADB write requests.
- Risks/study notes: protocol handling is highly ad hoc and device-specific; global LED request queuing and special key translation logic are subtle and worth tracing carefully.
