# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/gcore.c

Source group: `group-000373-d1ce6c966143`
Grouped report: `Docs/researches/groups/group-000373-d1ce6c966143_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/gcore.c`
General `gcore` regression inferior covering globals, statics, BSS, heap, stack locals, recursion, and string contents. Important symbols are `extern_array`, `static_array`, `un_initialized_array`, `heap_string`, `array_func`, `factorial_func`, and `terminal_func`; integration role is verifying core save/reload preserves varied storage classes and call stacks. Study note: `(void) static_array[0]` is a deliberate anti-elision anchor.
