# Research: sources/bpf-next/include/linux/linkmode.h

Source group: `group-003770-796ebe5a8e9b`
Grouped report: `Docs/researches/groups/group-003770-796ebe5a8e9b_research.md`

## `sources/bpf-next/include/linux/linkmode.h`
Thin wrapper around bitmap operations specialized for ethtool link mode masks. It provides zero/fill/copy/and/or/subset/intersection helpers, bit operations, and declarations for pause resolution/setters.

Integration role is ergonomic and type-consistent handling of `__ETHTOOL_LINK_MODE_MASK_NBITS` bitmaps across networking code. Risk is minimal; the main point is that all operations are dimensioned to the ethtool mask width.
