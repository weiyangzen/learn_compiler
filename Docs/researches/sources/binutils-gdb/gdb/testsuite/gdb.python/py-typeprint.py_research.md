# Research: sources/binutils-gdb/gdb/testsuite/gdb.python/py-typeprint.py

Source group: `group-000390-290cd1f3bc85`
Grouped report: `Docs/researches/groups/group-000390-290cd1f3bc85_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-typeprint.py`
Registers two Python type printers. `StringTypePrinter` installs into `gdb.type_printers`, while `OtherTypePrinter` is registered via `gdb.types.register_type_printer` on the first objfile; this tests both global and objfile-scoped type-printer mechanisms.
