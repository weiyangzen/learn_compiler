# Research: sources/bpf-next/arch/openrisc/include/asm/bitops/atomic.h

Source group: `group-000799-3d49ea12aab2`
Grouped report: `Docs/researches/groups/group-000799-3d49ea12aab2_research.md`

## `sources/bpf-next/arch/openrisc/include/asm/bitops/atomic.h`
Purpose: atomic bit set/clear/change/test helpers implemented with `l.lwa/l.swa` retry loops. Important functions are `set_bit`, `clear_bit`, `change_bit`, and test-and-* variants. Integration role: lockless bitfield primitives used across kernel subsystems; risk: no explicit barriers beyond `"memory"` clobbers, so semantics rely on generic locking wrappers where needed.
