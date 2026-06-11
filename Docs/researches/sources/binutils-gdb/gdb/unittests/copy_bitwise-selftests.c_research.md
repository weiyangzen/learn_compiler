# Research: sources/binutils-gdb/gdb/unittests/copy_bitwise-selftests.c

Source group: `group-000397-fe418bd402a1`
Grouped report: `Docs/researches/groups/group-000397-fe418bd402a1_research.md`

## `sources/binutils-gdb/gdb/unittests/copy_bitwise-selftests.c`
Exhaustive selftest for `copy_bitwise`, verifying arbitrary bit-offset/length copies under both LSB0 and MSB0 numbering. `bits_to_str`, `check_copy_bitwise`, and `copy_bitwise_tests` build expected bitstrings and compare them against actual transformed buffers across a broad search space; this is ABI/data-layout relevant because it exercises low-level bitfield movement logic where off-by-one and endian-numbering bugs are easy.
