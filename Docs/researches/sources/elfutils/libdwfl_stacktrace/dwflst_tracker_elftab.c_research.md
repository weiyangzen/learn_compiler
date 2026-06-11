# Research: sources/elfutils/libdwfl_stacktrace/dwflst_tracker_elftab.c

Source group: `group-004714-ac5f4814affd`
Grouped report: `Docs/researches/groups/group-004714-ac5f4814affd_research.md`

## `sources/elfutils/libdwfl_stacktrace/dwflst_tracker_elftab.c`
Instantiates the concurrent hash-table template for cached ELF entries, keyed by module name plus device/inode checks handled around the table. It depends on `libdwfl_stacktraceP.h` and `dynamicsizehash_concurrent.c`; the notable risk is that the `COMPARE` macro uses raw `strcmp` truthiness plus `dev`/`ino`, so understanding the template’s expected equality convention is essential before trusting collision behavior.
