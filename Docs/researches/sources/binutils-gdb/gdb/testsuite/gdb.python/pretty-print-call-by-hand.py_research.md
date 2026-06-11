# Research: sources/binutils-gdb/gdb/testsuite/gdb.python/pretty-print-call-by-hand.py

Source group: `group-000389-c08a516954ed`
Grouped report: `Docs/researches/groups/group-000389-c08a516954ed_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.python/pretty-print-call-by-hand.py`
Pretty-printer script for the previous target. `MytypePrinter.to_string()` calls `gdb.parse_and_eval("f()")` before formatting `mt.x`, and `ec_lookup_function` installs the printer for `struct mytype`, with helper toggles to enable/disable it. Depends on GDB Python pretty-printer hooks. Risk/study: deliberately re-enters evaluation while printing, which is exactly the edge case under test.
