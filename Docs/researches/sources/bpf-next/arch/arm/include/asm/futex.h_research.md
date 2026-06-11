# Research: sources/bpf-next/arch/arm/include/asm/futex.h

Source group: `group-000692-6d084011f515`
Grouped report: `Docs/researches/groups/group-000692-6d084011f515_research.md`

## `sources/bpf-next/arch/arm/include/asm/futex.h`
Purpose: ARM futex atomic-in-user implementation. Key pieces are `__futex_atomic_ex_table`, SMP vs non-SMP `__futex_atomic_op`, `futex_atomic_cmpxchg_inatomic`, and `arch_futex_atomic_op_inuser`; SMP uses `ldrex/strex` plus barriers, UP uses `TUSER` loads/stores with preemption disabled. Depends on uaccess, domain access macros, barriers, and exception tables; this is the arch backend for futex atomic operations on user memory. Risks/study: fault handling is encoded manually via exception tables, and UP correctness relies on preemption/IRQ/user-access discipline rather than true inter-CPU atomicity.
