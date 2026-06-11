# Research: sources/bpf-next/arch/openrisc/include/asm/atomic.h

Source group: `group-000799-3d49ea12aab2`
Grouped report: `Docs/researches/groups/group-000799-3d49ea12aab2_research.md`

## `sources/bpf-next/arch/openrisc/include/asm/atomic.h`
Purpose: LL/SC-style atomic integer operations using `l.lwa/l.swa`. It defines macro-generated `arch_atomic_{add,sub,and,or,xor}` variants, return/fetch forms, `arch_atomic_fetch_add_unless()`, and simple read/set helpers; it depends on `asm/cmpxchg.h`. Integration role: core atomic API backend; risk: all progress depends on correct retry semantics and availability of atomic load/store instructions.
