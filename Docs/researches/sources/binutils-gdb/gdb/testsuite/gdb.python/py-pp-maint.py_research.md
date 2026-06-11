# Research: sources/binutils-gdb/gdb/testsuite/gdb.python/py-pp-maint.py

Source group: `group-000390-290cd1f3bc85`
Grouped report: `Docs/researches/groups/group-000390-290cd1f3bc85_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-pp-maint.py`
Registers both function-based and collection-based pretty printers. `lookup_function_lookup_test`, `pp_s`, `pp_ss`, and `gdb.printing.FlagEnumerationPrinter("enum flag_enum")` together test basic-type lookup, lambdas as factories, pointer/value consistency checks, and flag-enum formatting. Risk/study note: `pp_s` raises if `b` does not point at `a`, so the inferior layout matters.
