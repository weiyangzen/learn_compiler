# Research: sources/binutils-gdb/gdb/python/python-traits.h

Source group: `group-000344-00eb9e4a7ed3`
Grouped report: `Docs/researches/groups/group-000344-00eb9e4a7ed3_research.md`

## `sources/binutils-gdb/gdb/python/python-traits.h`
- Purpose: defines type traits used to validate whether C++ structs used as custom Python object payloads are safe to allocate with `PyObject_New`.
- Important symbols: `gdb::is_python_allocatable<T>` and convenience variable template `is_python_allocatable_v<T>`.
- Behavior: the trait requires `std::is_trivially_destructible_v<T>` and `std::is_trivially_copyable_v<T>`; the comment explains why trivial default construction is not the actual criterion and gives `frame_info_ptr` as a motivating unsafe example.
- Dependencies: standard type traits only, inside namespace `gdb`.
- Integration role: multiple Python object structs in this subset use `static_assert (gdb::is_python_allocatable_v<...>)` to prevent embedding types whose constructors/destructors have side effects that CPython allocation/copying would skip.
- Risks/study notes: this is a compile-time safety net, not a runtime guarantee; safe usage still depends on callers manually initializing any non-POD fields after `PyObject_New`, but it prevents the most dangerous category of hidden-constructor/hidden-destructor bugs.
