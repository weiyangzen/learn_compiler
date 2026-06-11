# Research: sources/bpf-next/include/linux/kasan-tags.h

Source group: `group-003768-b425379879ac`
Grouped report: `Docs/researches/groups/group-003768-b425379879ac_research.md`

## `sources/bpf-next/include/linux/kasan-tags.h`
- Purpose: defines the tag value ranges used by tag-based KASAN modes.
- Important symbols: `KASAN_TAG_KERNEL`, `KASAN_TAG_INVALID`, `KASAN_TAG_MAX`, `KASAN_TAG_MIN`.
- Dependencies: `CONFIG_KASAN_HW_TAGS`.
- Integration role: shared constants for pointer/memory tag assignment and invalid-tag marking.
- Risks: `KASAN_TAG_MIN` changes by mode (`0xF0` for HW tags, `0x00` otherwise), so code must not assume one contiguous global random-tag range.
- Study notes: this file is pure constants; behavior lives elsewhere.
