# Research: sources/bpf-next/tools/include/linux/build_bug.h

Source group: `group-004418-55b691e52b68`
Grouped report: `Docs/researches/groups/group-004418-55b691e52b68_research.md`

## `sources/bpf-next/tools/include/linux/build_bug.h`
- Broader compile-time assertion header. It defines `BUILD_BUG_ON*`, `BUILD_BUG()`, `static_assert` wrapping, and `ASSERT_STRUCT_OFFSET()`.
- Important symbols: `BUILD_BUG_ON_MSG`, `BUILD_BUG_ON_NOT_POWER_OF_2`, and `BUILD_BUG_ON_INVALID`.
- Integration role: central metaprogramming safety layer used by bitfield and other low-level helpers.
