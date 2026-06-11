# Research: sources/binutils-gdb/gprofng/src/gmon_io.cc

Source group: `group-000474-394e88fc69f8`
Grouped report: `Docs/researches/groups/group-000474-394e88fc69f8_research.md`

## `sources/binutils-gdb/gprofng/src/gmon_io.cc`
Implements low-level gmon file I/O and top-level record dispatch. Important pieces are pointer-size/signedness detection from `core_bfd`, endian-aware scalar readers (`gmon_io_read_32`, `_64`, `_vma`), global state `gmon_input`/`gmon_file_version`, and `gmon_out_read`, which accepts only magic-tagged modern gmon files and dispatches tags to histogram, arc, and BB readers. Integration point is the raw parser front door for `gp-gmon`; study notes: format enums include BSD variants, but this implementation currently rejects non-magic formats, despite `gmon.h` still carrying legacy size definitions.
