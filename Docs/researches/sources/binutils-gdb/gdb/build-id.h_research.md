# Research: sources/binutils-gdb/gdb/build-id.h

Source group: `group-000286-d3fa1d908dcc`
Grouped report: `Docs/researches/groups/group-000286-d3fa1d908dcc_research.md`

## `sources/binutils-gdb/gdb/build-id.h`
- Purpose: Public declarations and small inline helpers for build-id retrieval, verification, lookup, formatting, and equality checks.
- Important symbols/configuration:
  - Retrieval/verification: `build_id_bfd_get`, `build_id_verify`.
  - Lookup: `build_id_to_debug_bfd`, `find_separate_debug_file_by_buildid`, `find_objfile_by_build_id`.
  - Helpers: `build_id_to_string`, overloaded `build_id_equal`.
- Dependencies:
  - Uses `gdb_bfd.h` and `gdbsupport/rsp-low.h`, plus `bfd_build_id` and `program_space/objfile` types.
- Integration role:
  - Exposes the build-id services used by symbol loading and separate-debug resolution logic elsewhere in GDB.
- Risks:
  - Inline helpers assert non-null arguments, so callers must validate beforehand.
- Study notes:
  - `find_objfile_by_build_id` is broader than `build_id_to_debug_bfd`: it is for locating the actual executable/shared object, not just `.debug` companions.
