# Research: sources/bpf-next/drivers/macintosh/ams/ams-input.c

Source group: `group-002068-3fe36ad6bad3`
Grouped report: `Docs/researches/groups/group-002068-3fe36ad6bad3_research.md`

## `sources/bpf-next/drivers/macintosh/ams/ams-input.c`
- Purpose: Optional joystick-style input interface for AMS data.
- Important symbols/config: module params `joystick` and `invert`, `ams_idev_poll()`, sysfs `joystick`, calibration fields `xcalib/ycalib/zcalib`.
- Dependencies/integration: polls through the shared `ams_sensors()` path and registers an `input_dev` attached to `ams_info.of_dev`.
- Risks/study notes: enabling input calibrates once at startup and then reports deltas; `ams_input_init()` ignores failures from the initial auto-enable path and still creates the sysfs attribute.
