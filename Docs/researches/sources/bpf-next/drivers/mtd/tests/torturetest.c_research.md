# Research: sources/bpf-next/drivers/mtd/tests/torturetest.c

Source group: `group-002348-3405eeec2270`
Grouped report: `Docs/researches/groups/group-002348-3405eeec2270_research.md`

## `sources/bpf-next/drivers/mtd/tests/torturetest.c`
- Purpose: aggressive erase/program endurance test for a chosen eraseblock range, optionally verifying each cycle.
- Important symbols/configuration: module params `eb`, `ebcnt`, `pgcnt`, `dev`, `gran`, `check`, `cycles_count`; patterns `patt_5A5`, `patt_A5A`, `patt_FF`; `check_eraseblock()` retries failed reads up to `RETRIES`; `report_corrupt()` prints detailed byte/bit diffs.
- Dependencies: MTD erase/write/read APIs, shared helpers, `ktime` for periodic progress timing.
- Integration role: long-run wear test and corruption detector for erase/program stability across repeated cycles.
- Risks: highest-impact test in this set; it is explicitly designed to wear flash. It can run indefinitely if `cycles_count` is unset. Verification reads only the configured tail pages when `pgcnt` is limited.
- Study notes: the alternating 0x55/0xAA per-page patterns are meant to stress different bit patterns and make data corruption visually diagnosable.
