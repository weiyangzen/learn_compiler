# Research: sources/binutils-gdb/gdb/testsuite/gdb.python/py-varobj.py

Source group: `group-000391-13db60c62c44`
Grouped report: `Docs/researches/groups/group-000391-13db60c62c44_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-varobj.py`
Registers a pretty-printer via `gdb.printing.register_pretty_printer` that returns `TestPrinter` for both `test` values and `test *` values. `to_string` always reports `"map"` and `children` yields one synthetic child, so integration is specifically about how varobjs consume pretty-printer text/children rather than about real formatting fidelity.
