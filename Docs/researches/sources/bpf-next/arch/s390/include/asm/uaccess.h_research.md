# Research: sources/bpf-next/arch/s390/include/asm/uaccess.h

Source group: `group-000866-c9761095e10f`
Grouped report: `Docs/researches/groups/group-000866-c9761095e10f_research.md`

## `sources/bpf-next/arch/s390/include/asm/uaccess.h`
Major s390 user-access implementation header covering `raw_copy_{from,to}_user`, keyed copies, `get_user`/`put_user`, string helpers, clear-user, kernel nofault copies, and keyed cmpxchg primitives. It leans heavily on `mvcos`, exception-table macros, and instrumentation hooks; the main risks are page-chunk retry semantics, fault-fixup correctness, and the many compiler-feature-dependent asm-goto variants.
