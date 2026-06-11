# Research: sources/bpf-next/arch/s390/include/asm/word-at-a-time.h

Source group: `group-000866-c9761095e10f`
Grouped report: `Docs/researches/groups/group-000866-c9761095e10f_research.md`

## `sources/bpf-next/arch/s390/include/asm/word-at-a-time.h`
Provides s390 word-at-a-time zero-byte detection helpers and a fault-tolerant unaligned kernel-word load using exception-table zero-padding. It plugs into generic string/search code, with endianness/bit-order encoded in helpers like `find_zero()` and `zero_bytemask()`.
