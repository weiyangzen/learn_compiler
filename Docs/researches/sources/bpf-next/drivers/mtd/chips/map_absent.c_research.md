# Research: sources/bpf-next/drivers/mtd/chips/map_absent.c

Source group: `group-002330-dc9b4690bae6`
Grouped report: `Docs/researches/groups/group-002330-dc9b4690bae6_research.md`

## `sources/bpf-next/drivers/mtd/chips/map_absent.c`
- Purpose: placeholder chip driver that exposes an `MTD_ABSENT` device when no real chip is present, preserving expected device-node layout.
- Important symbols: `map_absent_probe()` builds the placeholder `mtd_info`; `_read`, `_write`, and `_erase` all return `-ENODEV`.
- Dependencies: only the generic map/chip-driver registration framework and MTD core types.
- Integration role: intended as a fallback after a real probe fails; comments show the expected `do_map_probe("map_absent", ...)` pattern.
- Risks and study notes: behavior is deliberately inert; the main point is that open/read/write/erase failures are runtime-visible rather than probe-time-visible.
