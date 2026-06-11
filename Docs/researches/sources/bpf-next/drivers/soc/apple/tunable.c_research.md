# Research: sources/bpf-next/drivers/soc/apple/tunable.c

Source group: `group-003285-2febf5924e39`
Grouped report: `Docs/researches/groups/group-003285-2febf5924e39_research.md`

## `sources/bpf-next/drivers/soc/apple/tunable.c`
- Purpose: parses and applies bootloader-supplied Apple hardware “tunables” encoded as `(offset, mask, value)` triples.
- Important symbols: `devm_apple_tunable_parse()` validates DT property layout against a resource window; `apple_tunable_apply()` performs masked read-modify-write sequences.
- Dependencies/config: DT property parsing, MMIO access, exported `linux/soc/apple/tunable.h` types.
- Integration role: helper library for Apple drivers that need per-device/per-boot-stage register patch lists rather than fixed constants.
- Risks: no locking around apply; callers must ensure exclusive access to the target register block when applying tunables.
- Study notes: parse-time sanity checks intentionally catch bootloader bugs such as unaligned offsets or offsets outside the target resource.
