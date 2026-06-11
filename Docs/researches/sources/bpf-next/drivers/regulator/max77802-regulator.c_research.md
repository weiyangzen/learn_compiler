# Research: sources/bpf-next/drivers/regulator/max77802-regulator.c

Source group: `group-003126-c283ff49b647`
Grouped report: `Docs/researches/groups/group-003126-c283ff49b647_research.md`

## `sources/bpf-next/drivers/regulator/max77802-regulator.c`
- Purpose: large PMIC regulator driver for MAX77802, covering 10 bucks and a broad LDO set with multiple enable-control logics and suspend semantics.
- Important symbols/config: `max77802_get_opmode_shift()` handles three enable encoding families; separate ops tables model logic1/logic2 LDOs and different buck groups; descriptor macros encode supply names, voltage ranges, and per-group ramp tables (`max77802_buck234_ramp_table`, `max77802_buck16_ramp_table`).
- Dependencies/integration: platform child under `max77686`-family MFD, using parent regmap; probe reads each rail’s current enable register to seed cached `opmode[]`, defaulting OFF to NORMAL after warm reboot.
- Risks/study notes: suspend-mode behavior is intentionally forgiving and sometimes warns without failing, so bad board constraints may be easy to miss; correctness depends heavily on the hard-coded rail/group classification baked into macros and `get_opmode_shift()`.
