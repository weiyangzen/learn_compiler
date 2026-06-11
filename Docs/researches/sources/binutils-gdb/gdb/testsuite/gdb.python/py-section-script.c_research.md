# Research: sources/binutils-gdb/gdb/testsuite/gdb.python/py-section-script.c

Source group: `group-000390-290cd1f3bc85`
Grouped report: `Docs/researches/groups/group-000390-290cd1f3bc85_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-section-script.c`
Autoload-script section test with explicit `.debug_gdb_scripts` emission via inline assembly. It embeds both repeated Python-file entries and repeated inline-script text entries using `SECTION_SCRIPT_ID_*` macros from `gdb/section-scripts.h`, then defines `struct ss` for the loaded printer. ABI/tooling relevance is high because the test validates section format, deduplication, and autoload behavior.
