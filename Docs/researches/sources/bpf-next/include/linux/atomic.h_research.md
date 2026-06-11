# Research: sources/bpf-next/include/linux/atomic.h

Source group: `group-003741-6abdc1c8b840`
Grouped report: `Docs/researches/groups/group-003741-6abdc1c8b840_research.md`

## `sources/bpf-next/include/linux/atomic.h`
- Purpose: machine-independent front-end for atomic operations, especially memory-ordering wrappers layered atop arch-provided relaxed primitives.
- Important symbols: conditional-load helpers (`atomic_cond_read_*`, `atomic64_cond_read_*`), fence customization hooks (`__atomic_*_fence`), wrapper generators `__atomic_op_acquire/release/fence`, and inclusion of fallback/instrumented/atomic-long layers.
- Dependencies/integration: depends on `asm/atomic.h`, `asm/barrier.h`, and architecture support; this header is the bridge between arch atomics and generic callers.
- Risks/study notes: the core design assumption is “relaxed primitive exists, ordering is added here unless arch overrides.” Understanding which operations are arch-fully-ordered vs wrapper-ordered is essential when auditing memory ordering.
