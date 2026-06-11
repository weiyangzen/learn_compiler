# Research: sources/bpf-next/arch/x86/lib/atomic64_cx8_32.S

Source group: `group-000946-0ab96f77daf1`
Grouped report: `Docs/researches/groups/group-000946-0ab96f77daf1_research.md`

## `sources/bpf-next/arch/x86/lib/atomic64_cx8_32.S`
32-bit `atomic64_t` implementation for 586+ CPUs using `cmpxchg8b`, providing lock-based atomic semantics without globally disabling interrupts. Key routines are `atomic64_*_cx8` variants, with looped compare-exchange patterns and macros generating add/sub/inc/dec return paths; `read64` deliberately uses `LOCK_PREFIX` because plain `cmpxchg8b` writes even on compare. It depends on `CONFIG_X86_CX8`-class hardware semantics and low-level register calling conventions. Study notes: this is the “real” scalable 32-bit implementation; compare its retry loops and condition handling against the 386 variant to understand kernel atomic API guarantees.
