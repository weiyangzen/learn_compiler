# Research: sources/binutils-gdb/binutils/not-strip.c

Source group: `group-000158-50a33aec1af6`
Grouped report: `Docs/researches/groups/group-000158-50a33aec1af6_research.md`

## `sources/binutils-gdb/binutils/not-strip.c`
- Purpose: build-time specialization wrapper that compiles `objcopy.c` in forced non-`strip` mode.
- Important symbols/config: macro `is_strip 0`, then inclusion of `objcopy.c`.
- Dependencies: `objcopy.c`.
- Integration role: produces a pure `objcopy` personality.
- Risks: same preprocessor-coupling tradeoff as the other wrapper files.
- Study notes: simplest of the strip/objcopy selector variants; behavior lives entirely in the included source.
