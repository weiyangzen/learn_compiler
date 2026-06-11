# Research: sources/binutils-gdb/binutils/is-strip.c

Source group: `group-000158-50a33aec1af6`
Grouped report: `Docs/researches/groups/group-000158-50a33aec1af6_research.md`

## `sources/binutils-gdb/binutils/is-strip.c`
- Purpose: build-time specialization wrapper that compiles `objcopy.c` in forced `strip` mode.
- Important symbols/config: macro `is_strip 1`, then inclusion of `objcopy.c`.
- Dependencies: whatever `objcopy.c` requires.
- Integration role: creates a `strip` personality from shared `objcopy` implementation.
- Risks: same macro-coupling pattern as `is-ranlib.c`; debugging can be awkward because line ownership effectively lives in `objcopy.c`.
- Study notes: sibling files `not-strip.c` and `maybe-strip.c` show alternative fixed/runtime mode selection.
