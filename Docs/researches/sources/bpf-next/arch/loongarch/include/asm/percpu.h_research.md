# Research: sources/bpf-next/arch/loongarch/include/asm/percpu.h

Source group: `group-000748-9d07666d3c98`
Grouped report: `Docs/researches/groups/group-000748-9d07666d3c98_research.md`

## `sources/bpf-next/arch/loongarch/include/asm/percpu.h`
- Purpose/keys: per-CPU access layer using `$r21`/`PERCPU_BASE_KS`, with `set_my_cpu_offset()`, AMO-based add/and/or ops, direct `ldx/stx` reads/writes on 64-bit, and protected `xchg/cmpxchg`.
- Deps/role: depends on CSR access, cmpxchg, preemption control, and optional explicit reloc models for modules; this is the fast path for percpu variable access.
- Risks/notes: register convention is architectural ABI; AMO helpers assume size 4 or 8 only, and correctness depends on preemption disable plus hardware AMO availability.
