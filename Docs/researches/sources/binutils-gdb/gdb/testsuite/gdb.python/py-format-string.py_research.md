# Research: sources/binutils-gdb/gdb/testsuite/gdb.python/py-format-string.py

Source group: `group-000390-290cd1f3bc85`
Grouped report: `Docs/researches/groups/group-000390-290cd1f3bc85_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-format-string.py`
Pretty-printer script for the `point` type that also records `gdb.print_options()` into `saved_options`. `PointPrinter.to_string` returns `"No Data"` under summary mode or a full coordinate string otherwise; study note is that this explicitly verifies print-option propagation into Python printers.
