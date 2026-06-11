# Research: sources/binutils-gdb/gdbsupport/owning_intrusive_list.h

Source group: `group-000415-88c5fdb7013b`
Grouped report: `Docs/researches/groups/group-000415-88c5fdb7013b_research.md`

## `sources/binutils-gdb/gdbsupport/owning_intrusive_list.h`
Purpose: owning wrapper around `intrusive_list` that manages element lifetime with `std::unique_ptr`.

Key symbols: `owning_intrusive_list<T, AsNode>` privately inherits `intrusive_list`; ownership-taking `push_front/back`, `insert`, `emplace*`, destroying `pop_*`, `erase`, `clear`, and ownership-releasing `release_ret release(const_iterator)`.

Dependencies/integration: depends on `intrusive_list.h`; assumes intrusive nodes are embedded in `T` and unlinking is available via base API.

Risks/study notes: ownership transfers via `elem.release()`; any element inserted must have been heap-allocated compatibly with `delete`; `splice` preserves ownership semantics across lists.
