# Research: sources/binutils-gdb/config/zlib.m4

Source group: `group-000167-d49da3a65c18`
Grouped report: `Docs/researches/groups/group-000167-d49da3a65c18_research.md`

## `sources/binutils-gdb/config/zlib.m4`
Defines `AM_ZLIB`, which selects between the in-tree zlib and a system zlib based on `--with-system-zlib`. By default it sets `zlibdir` and `zlibinc` to the sibling `../zlib` build/source directories, and clears them when the system library is requested. Its role is simple configure-time plumbing for include/library search paths. Study note: it does not itself validate system zlib presence; that responsibility must exist elsewhere or be delegated to the linker.
