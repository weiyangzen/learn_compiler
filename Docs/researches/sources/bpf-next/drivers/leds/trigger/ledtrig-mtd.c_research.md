# Research: sources/bpf-next/drivers/leds/trigger/ledtrig-mtd.c

Source group: `group-002068-3fe36ad6bad3`
Grouped report: `Docs/researches/groups/group-002068-3fe36ad6bad3_research.md`

## `sources/bpf-next/drivers/leds/trigger/ledtrig-mtd.c`
- Purpose: MTD/NAND activity trigger pair.
- Important symbols/config: exported `ledtrig_mtd_activity()`, triggers `"mtd"` and `"nand-disk"`.
- Dependencies/integration: MTD code can call the helper to emit oneshot blinks.
- Risks/study notes: same simple oneshot model as `ledtrig-disk`; no richer state.
