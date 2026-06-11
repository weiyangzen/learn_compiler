# Research: sources/binutils-gdb/gdb/testsuite/gdb.python/py-section-script.py

Source group: `group-000390-290cd1f3bc85`
Grouped report: `Docs/researches/groups/group-000390-290cd1f3bc85_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-section-script.py`
Progspace pretty-printer script meant to be autoloaded from `.debug_gdb_scripts`. It registers `pp_ss` for `ss`, so the real integration role is verifying that section-based autoload runs this file once and in the correct scope.
