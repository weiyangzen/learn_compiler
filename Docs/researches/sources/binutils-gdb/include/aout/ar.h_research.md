# Research: sources/binutils-gdb/include/aout/ar.h

Source group: `group-000477-8354494aa1e9`
Grouped report: `Docs/researches/groups/group-000477-8354494aa1e9_research.md`

## `sources/binutils-gdb/include/aout/ar.h`
Defines GNU/BSD-style archive magic strings and `struct ar_hdr`, including thin archive magic and the `ARMAP_TIME_OFFSET` rule for symbol-table members. It is an on-disk ABI header for archive readers/writers; the notable caveat is that consumers must also respect external archive conventions like even-byte member alignment.
