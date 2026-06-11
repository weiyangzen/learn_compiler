# Research: sources/binutils-gdb/gdb/testsuite/gdb.debuginfod/solib-with-dwz-foo.c

Source group: `group-000379-4a1192247321`
Grouped report: `Docs/researches/groups/group-000379-4a1192247321_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.debuginfod/solib-with-dwz-foo.c`
Purpose: second shared-library component for the DWZ test. It defines `foo_data_type`, callback invoker `do_callback`, and `process_foo_data` whose behavior changes under external macro `FOO2`; includes the shared inline helper header. Study note: the large trailing comment is intentional so some requested line numbers have no later line-table entry, making source lookup behavior testable.
