# Research: sources/binutils-gdb/gdb/testsuite/gdb.gdb/python-helper.cc

Source group: `group-000388-c48be80ca2a9`
Grouped report: `Docs/researches/groups/group-000388-c48be80ca2a9_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.gdb/python-helper.cc`
Simple C++ helper for Python-facing GDB tests: `struct CC` has a constructor, method `a_method`, and global instance `global_c`. It supplies a known class/object shape in debug info for Python API inspection; risk is minimal, but tests will depend on stable field and method naming.
