# Research: sources/bpf-next/arch/microblaze/include/asm/futex.h

Source group: `group-000764-b290c94ae7f3`
Grouped report: `Docs/researches/groups/group-000764-b290c94ae7f3_research.md`

## `sources/bpf-next/arch/microblaze/include/asm/futex.h`
Purpose: futex atomic operations implemented with MicroBlaze load-linked/store-conditional style instructions (`lwx`/`swx`) plus exception tables. Important APIs are `arch_futex_atomic_op_inuser()` and `futex_atomic_cmpxchg_inatomic()`. Risk is correctness under user faults and limited op coverage (`SET/ADD/OR/ANDN/XOR` only); study the inline asm retry/fixup flow.
