# Research: sources/binutils-gdb/gdb/testsuite/gdb.python/py-nested-maps.py

Source group: `group-000390-290cd1f3bc85`
Grouped report: `Docs/researches/groups/group-000390-290cd1f3bc85_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-nested-maps.py`
Pretty printers for map-like display hints. `pp_map` and `pp_map_map` yield alternating key/value children and declare `display_hint() == "map"`, with separate lookup paths for stripped structs and typedefs; study point is how nested map printers compose.
