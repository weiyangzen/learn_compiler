# Research: sources/babeltrace/src/cpp-common/bt2c/make-span.hpp

Source group: `group-000014-241e6684d823`
Grouped report: `Docs/researches/groups/group-000014-241e6684d823_research.md`

## `sources/babeltrace/src/cpp-common/bt2c/make-span.hpp`
- Purpose: C++11 type-deduction helpers for building `bt2s::span`.
- Important symbols: `makeSpan(T *ptr, size_t count)` and `makeSpan(T *first, T *last)`.
- Dependencies/integration: thin wrappers over `nonstd::make_span`.
- Risks/study notes: purely ergonomic; caller still owns lifetime of the underlying storage.
