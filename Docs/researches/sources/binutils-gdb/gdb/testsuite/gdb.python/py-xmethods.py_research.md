# Research: sources/binutils-gdb/gdb/testsuite/gdb.python/py-xmethods.py

Source group: `group-000391-13db60c62c44`
Grouped report: `Docs/researches/groups/group-000391-13db60c62c44_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-xmethods.py`
Defines both `SimpleXMethodMatcher`-based and custom `XMethodMatcher`/`XMethodWorker` implementations for classes `dop::A`, `B`, `E`, and template `G<T>`. Important symbols are the worker classes (`E_method_*`, `G_*_worker`) plus precomputed `gdb.Type` handles; integration is through global registration against `gdb` and `gdb.current_progspace()`, with risks around regex-based type parsing and dependence on exact demangled tags.
