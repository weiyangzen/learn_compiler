# Research: sources/bpf-next/arch/openrisc/include/asm/cmpxchg.h

Source group: `group-000799-3d49ea12aab2`
Grouped report: `Docs/researches/groups/group-000799-3d49ea12aab2_research.md`

## `sources/bpf-next/arch/openrisc/include/asm/cmpxchg.h`
Purpose: `cmpxchg`/`xchg` implementations for 1/2/4-byte objects. Important functions are `cmpxchg_u32`, `xchg_u32`, small-width adapters `cmpxchg_small`/`xchg_small`, size-dispatchers `__cmpxchg`/`__arch_xchg`, and public macros `arch_cmpxchg`/`arch_xchg`; it depends on endianness and bitfield math. Integration role: foundational atomic primitive backend; risk: subword ops emulate via whole-word CAS and are sensitive to alignment/endianness.
