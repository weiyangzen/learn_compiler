# Research: sources/binutils-gdb/gprofng/src/gp-archive.h

Source group: `group-000474-394e88fc69f8`
Grouped report: `Docs/researches/groups/group-000474-394e88fc69f8_research.md`

## `sources/binutils-gdb/gprofng/src/gp-archive.h`
Declares archive mode flags and the `er_archive` application class. The enum bitmask distinguishes “nothing”, executable-only, used-only, source-only, and all-file archiving; the class surface shows the main workflow (`start`) and private helpers for CLI parsing, file copying, filtering, env processing, and load-object collection. This header is the public shape of the archive tool; note the comment on `s_option` says `-s` even though the implementation uses `-a`, which is a minor drift worth remembering.
