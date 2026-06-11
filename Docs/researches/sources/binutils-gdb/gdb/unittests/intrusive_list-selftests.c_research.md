# Research: sources/binutils-gdb/gdb/unittests/intrusive_list-selftests.c

Source group: `group-000398-7405ee05b8b4`
Grouped report: `Docs/researches/groups/group-000398-7405ee05b8b4_research.md`

## `sources/binutils-gdb/gdb/unittests/intrusive_list-selftests.c`
- Purpose: comprehensive test suite for `intrusive_list` and `owning_intrusive_list`, covering move/swap/splice/insert/erase/front/back/clear/release and node linkage state.
- Important symbols: `item_with_base`, `item_with_member`, `verify_items`, templated `intrusive_list_test` and `owning_intrusive_list_test`, global `items_alive`.
- Dependencies: `gdbsupport/intrusive_list.h`, `owning_intrusive_list.h`, `unordered_set.h`, `DISABLE_COPY_AND_ASSIGN`, `intrusive_member_node`.
- Integration role: verifies both embedding styles for intrusive hooks (base inheritance vs member hook) and ownership variants (`owning_intrusive_list` with `unique_ptr`/emplace APIs).
- Risks/study notes: `items_alive` is a global lifetime oracle, making destructor behavior part of the test contract; `verify_items` checks forward and reverse links, so failures may indicate broken bidirectional invariants rather than content only.
