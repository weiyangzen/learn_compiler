# Research: sources/babeltrace/tests/utils/catch2/catch2/internal/catch_noncopyable.hpp

Source group: `group-000044-3832d9af67ed`
Grouped report: `Docs/researches/groups/group-000044-3832d9af67ed_research.md`

## `sources/babeltrace/tests/utils/catch2/catch2/internal/catch_noncopyable.hpp`
Purpose: declares `Detail::NonCopyable`, deleting copy and move operations for derived classes. Integration role is a small base for RAII/helper types like `Section` and `ReusableStringStream`; study note is that it forbids moves as well, not just copies.
