# Research: sources/binutils-gdb/gdb/testsuite/gdb.python/py-prettyprint.py

Source group: `group-000390-290cd1f3bc85`
Grouped report: `Docs/researches/groups/group-000390-290cd1f3bc85_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-prettyprint.py`
Comprehensive pretty-printer suite. It covers raw value returns (`string_print`), container children/display hints, exception-raising iterators, lazy strings, display-hint failure, child lists, returned `gdb.Value` from `to_string`, typedef-specific printers, and enable/disable toggling for lookup hooks. Dependencies are broad on `gdb.Value`, `lazy_string`, `parse_and_eval`, display-hint contracts, and regex-based type matching; risks are intentional exception paths and printer recursion/value-conversion subtleties.
