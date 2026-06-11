# Research: sources/binutils-gdb/gdb/unittests/int-array-iterator.h

Source group: `group-000398-7405ee05b8b4`
Grouped report: `Docs/researches/groups/group-000398-7405ee05b8b4_research.md`

## `sources/binutils-gdb/gdb/unittests/int-array-iterator.h`
- Purpose: defines a minimal forward iterator over integer arrays for unit tests.
- Important symbols: `int_array_iterator`, `operator==`, `operator!=`, `operator++`, `operator*`, members `m_array`, `m_size`, `m_cur_idx`.
- Dependencies: `gdbsupport/selftest.h` for defensive `SELF_CHECK`, `<iterator>` for `std::forward_iterator_tag`.
- Integration role: reusable custom iterator for testing generic iterator/range utilities against non-STL iterators.
- Risks/study notes: past-the-end is represented by `m_array == nullptr`; equality assumes iterators from the same underlying array and asserts if mixed, so it is intentionally stricter than general-purpose STL iterators.
