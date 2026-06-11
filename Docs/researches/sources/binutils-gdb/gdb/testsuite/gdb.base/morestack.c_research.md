# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/morestack.c

Source group: `group-000373-d1ce6c966143`
Grouped report: `Docs/researches/groups/group-000373-d1ce6c966143_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/morestack.c`
Split-stack stress test: reserves VM space, lowers RLIMIT_STACK, then recursively calls `down(1000)` with a 10KB local buffer per frame and markers for hit/miss. Important dependencies are `setrlimit`, `mmap/munmap`, `use_buffer`, `marker_hit`, `marker_miss`, and comments about `-fsplit-stack`; integration role is verifying stack extension/unwind behavior. Risk is platform specificity and intentional exhaustion if split stacks fail.
