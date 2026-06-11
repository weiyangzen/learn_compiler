# Research: sources/binutils-gdb/gas/testsuite/gas/riscv/tlsdesc.s

Source group: `group-000263-2d9d01a35b3f`
Grouped report: `Docs/researches/groups/group-000263-2d9d01a35b3f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/riscv/tlsdesc.s`
Purpose: positive TLS descriptor relocation test. Important symbols/config are `.tbss` objects `sg1`/`sl1`, labels `.desc1/.desc2`, and the `%tlsdesc_hi/load_lo/add_lo/call` relocation sequence. Integration role is ABI/binary-tooling correctness for TLS descriptors; risk is relocation pairing or local/global TLS treatment.
