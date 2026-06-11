# Research: sources/bpf-next/arch/openrisc/include/asm/bitops/__ffs.h

Source group: `group-000799-3d49ea12aab2`
Grouped report: `Docs/researches/groups/group-000799-3d49ea12aab2_research.md`

## `sources/bpf-next/arch/openrisc/include/asm/bitops/__ffs.h`
Purpose: arch `__ffs()` implementation when instruction `l.ff1` is available. Under `CONFIG_OPENRISC_HAVE_INST_FF1` it emits one instruction and returns `ret - 1`; otherwise it falls back to generic code. Integration role: fast find-first-set primitive; risk: depends on config accurately reflecting hardware ISA.
