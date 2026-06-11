# Research: sources/binutils-gdb/gdbsupport/next-iterator.h

Source group: `group-000415-88c5fdb7013b`
Grouped report: `Docs/researches/groups/group-000415-88c5fdb7013b_research.md`

## `sources/binutils-gdb/gdbsupport/next-iterator.h`
Purpose: tiny forward iterator adapter for intrusive singly linked lists where nodes expose a `next` field.

Key symbols: `next_iterator<T>` stores `T *m_item`, dereferences to `T*`, advances with `m_item = m_item->next`; `next_range<T>` aliases `iterator_range<next_iterator<T>>`.

Dependencies/integration: depends on `gdbsupport/iterator-range.h`; intended for legacy GDB list types rather than STL containers.

Risks/study notes: `operator++` assumes non-null `m_item`; the node contract is purely structural (`T` must have `next`), so misuse fails at compile time or crashes at runtime.
