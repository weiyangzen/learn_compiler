# Research: sources/bpf-next/arch/arm64/include/asm/percpu.h

Source group: `group-000728-3f88e9b1bc09`
Grouped report: `Docs/researches/groups/group-000728-3f88e9b1bc09_research.md`

## `sources/bpf-next/arch/arm64/include/asm/percpu.h`
- Purpose: arm64 per-CPU access implementation, including TPIDR-based offset selection and arch-specific read/write/add/or/and/xchg/cmpxchg helpers.
- Key symbols/config: `set_my_cpu_offset()`, `__{hyp,kern}_my_cpu_offset()`, many generated `__percpu_*` primitives built on LL/SC or LSE, protected `this_cpu_*` wrappers, and nVHE overrides for `per_cpu_offset` and raw access under `CONFIG_DEBUG_PREEMPT`.
- Integration/risk/study: depends on alternative patching, cmpxchg, sysregs, preemption, and `lse.h`; this is performance- and correctness-critical infrastructure, especially around preemption disabling and VHE/nVHE TPIDR selection.
