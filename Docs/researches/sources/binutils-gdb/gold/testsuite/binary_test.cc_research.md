# Research: sources/binutils-gdb/gold/testsuite/binary_test.cc

Source group: `group-000447-e7df57b22008`
Grouped report: `Docs/researches/groups/group-000447-e7df57b22008_research.md`

## `sources/binutils-gdb/gold/testsuite/binary_test.cc`
Runtime test for binary input support, using linker-provided symbols `_binary_binary_txt_{start,end,size}` and asserting that contents match `binary.in`. Dependencies are libc headers and gold’s naming convention for binary symbols; the key study point is that `_size` is treated as an address-sized integer value.
