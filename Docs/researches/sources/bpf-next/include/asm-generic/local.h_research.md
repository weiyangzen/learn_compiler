# Research: sources/bpf-next/include/asm-generic/local.h

Source group: `group-003712-5975078febf7`
Grouped report: `Docs/researches/groups/group-003712-5975078febf7_research.md`

## `sources/bpf-next/include/asm-generic/local.h`
- Purpose: default `local_t` API implemented on top of `atomic_long_t`.
- Key symbols: `local_t`, `LOCAL_INIT`, `local_read/set/inc/...`, cmpxchg/xchg helpers, and non-atomic `__local_*`.
- Dependencies/integration: used for per-CPU-ish counters where some arches could do cheaper CPU-local atomics.
- Risks/study notes: comments note this generic version is “rather pointless” performance-wise; semantics are correct but not exploiting CPU-local hardware.
