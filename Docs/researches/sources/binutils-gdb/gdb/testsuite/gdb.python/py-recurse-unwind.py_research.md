# Research: sources/binutils-gdb/gdb/testsuite/gdb.python/py-recurse-unwind.py

Source group: `group-000390-290cd1f3bc85`
Grouped report: `Docs/researches/groups/group-000390-290cd1f3bc85_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-recurse-unwind.py`
Unwinder that never claims frames but intentionally calls back into GDB (`read_register`, `parse_and_eval`) while sniffing to detect recursive re-entry. `TestUnwinder` tracks `recurse_level`, configurable `test` modes, and a call count; the main study point is guarding against unwinder recursion triggered by symbol/register evaluation.
