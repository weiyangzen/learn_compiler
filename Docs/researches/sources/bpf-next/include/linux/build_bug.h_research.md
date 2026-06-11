# Research: sources/bpf-next/include/linux/build_bug.h

Source group: `group-003747-57281c885a10`
Grouped report: `Docs/researches/groups/group-003747-57281c885a10_research.md`

## `sources/bpf-next/include/linux/build_bug.h`
Purpose: canonical compile-time assertion utilities for the kernel. Important symbols are `BUILD_BUG_ON_ZERO`, `BUILD_BUG_ON[_MSG]`, `BUILD_BUG`, `static_assert`, `BUILD_BUG_ON_INVALID`, power-of-two checks, and `ASSERT_STRUCT_OFFSET`. Dependency is mainly compiler assertion machinery from `linux/compiler.h`; integration role is enforcing layout and constant-expression invariants in headers and C files. Risk/study note: `BUILD_BUG_ON` and `static_assert` have inverted success/failure conditions, so misuse is easy in review.
