# Research: sources/bpf-next/arch/csky/include/asm/futex.h

Source group: `group-000744-689464a260f7`
Grouped report: `Docs/researches/groups/group-000744-689464a260f7_research.md`

## `sources/bpf-next/arch/csky/include/asm/futex.h`
- Purpose: SMP futex atomic user-memory ops.
- Key symbols: `arch_futex_atomic_op_inuser()`, `futex_atomic_cmpxchg_inatomic()`, `__futex_atomic_op` macro using `ldex.w/stex.w` plus exception-table fixups.
- Dependencies/integration: ties futex core to csky LL/SC and uaccess rules; generic fallback on !SMP.
- Risks: user-memory faults are handled via inline extable entries; barrier macros `__atomic_pre/post_full_fence()` are assumed available elsewhere.
- Study notes: classic arch futex pattern with handwritten fault-tolerant asm.
