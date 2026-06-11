# Research: sources/binutils-gdb/gold/testsuite/debug_msg.sh

Source group: `group-000447-e7df57b22008`
Grouped report: `Docs/researches/groups/group-000447-e7df57b22008_research.md`

## `sources/binutils-gdb/gold/testsuite/debug_msg.sh`
Large diagnostic oracle for `debug_msg.cc`, checking undefined-reference source mapping, compressed-debug behavior, shared-object behavior, and ODR violation detection/non-detection. It depends heavily on regexes against file names and line numbers; this is one of the more brittle but highest-signal diagnostic tests in the set.
