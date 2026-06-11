# Research: sources/binutils-gdb/gprofng/src/gmon_io.h

Source group: `group-000474-394e88fc69f8`
Grouped report: `Docs/researches/groups/group-000474-394e88fc69f8_research.md`

## `sources/binutils-gdb/gprofng/src/gmon_io.h`
Declares the gmon input API and input-kind bitmask flags. `File_Format` exposes `FF_AUTO`, `FF_MAGIC`, and legacy format names, while globals `gmon_input` and `gmon_file_version` let downstream code inspect what was seen. This header is the thin contract between the gmon reader and higher-level import code; note the API is intentionally BFD-centric because `bfd_vma` is part of the signature.
