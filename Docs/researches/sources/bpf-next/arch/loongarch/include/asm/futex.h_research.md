# Research: sources/bpf-next/arch/loongarch/include/asm/futex.h

Source group: `group-000747-afc08743298a`
Grouped report: `Docs/researches/groups/group-000747-afc08743298a_research.md`

## `sources/bpf-next/arch/loongarch/include/asm/futex.h`
Implements futex atomic ops on user memory with LL/SC and exception-table fixups. `arch_futex_atomic_op_inuser()` supports `SET/ADD/OR/ANDN/XOR`, and `futex_atomic_cmpxchg_inatomic()` performs checked user cmpxchg with `access_ok`, pagefault disable, and `_ASM_EXTABLE_UACCESS_ERR`. Integration is futex fast paths; the key study point is fault recovery through extables rather than explicit branches.
