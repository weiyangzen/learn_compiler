# Research: sources/bpf-next/drivers/leds/trigger/ledtrig-disk.c

Source group: `group-002068-3fe36ad6bad3`
Grouped report: `Docs/researches/groups/group-002068-3fe36ad6bad3_research.md`

## `sources/bpf-next/drivers/leds/trigger/ledtrig-disk.c`
- Purpose: Disk-activity trigger set for generic, read-only, and write-only activity.
- Important symbols/config: `ledtrig_disk_activity(bool write)`, `BLINK_DELAY`, triggers `"disk-activity"`, `"disk-read"`, `"disk-write"`.
- Dependencies/integration: storage code can call the exported helper to emit one-shot blinks.
- Risks/study notes: no throttling or aggregation beyond the LED core’s oneshot blink behavior.
