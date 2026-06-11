# Research: sources/bpf-next/arch/s390/include/asm/futex.h

Source group: `group-000865-d3b8050d756b`
Grouped report: `Docs/researches/groups/group-000865-d3b8050d756b_research.md`

## `sources/bpf-next/arch/s390/include/asm/futex.h`
Implements s390 futex atomic ops in user memory via inline asm plus exception-table recovery. `FUTEX_OP_FUNC` generates `__futex_atomic_{set,add,or,and,xor}` using `sacf` user-access enablement, `cs` retry loops, and instrumentation hooks for KMSAN/usercopy tracking; `arch_futex_atomic_op_inuser()` dispatches Linux futex opcodes, and `futex_atomic_cmpxchg_inatomic()` provides cmpxchg with fault handling. Dependencies are `uaccess`, `mmu_context` SACF helpers, extable macros, and futex core; main risks are correctness of access-mode switching and subtle interaction between fault paths, usercopy instrumentation, and retry loops.
