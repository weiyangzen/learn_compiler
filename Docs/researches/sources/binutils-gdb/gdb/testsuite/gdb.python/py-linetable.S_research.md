# Research: sources/binutils-gdb/gdb/testsuite/gdb.python/py-linetable.S

Source group: `group-000390-290cd1f3bc85`
Grouped report: `Docs/researches/groups/group-000390-290cd1f3bc85_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-linetable.S`
Hand-written assembly plus DWARF sections modeling `py-linetable.c`. It exposes precise `.loc`, `debug_info`, `debug_abbrev`, and `debug_aranges` content for linetable/symtab tests; the ABI/tooling relevance is high because this bypasses compiler DWARF generation and directly tests GDB’s consumer behavior.
