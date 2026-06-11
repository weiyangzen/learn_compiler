# Research: sources/bpf-next/include/asm-generic/qrwlock.h

Source group: `group-003712-5975078febf7`
Grouped report: `Docs/researches/groups/group-003712-5975078febf7_research.md`

## `sources/bpf-next/include/asm-generic/qrwlock.h`
- Purpose: generic queued reader-writer lock algorithms.
- Key symbols: state masks `_QW_*`, reader bias `_QR_BIAS`, `queued_read/write_{lock,trylock,unlock}`, `queued_rwlock_is_contended`, and `arch_*` remaps.
- Dependencies/integration: uses `atomic_t`, memory barriers, `arch_spin_is_locked`, and external slowpaths.
- Risks/study notes: fairness and progress depend on the underlying spinlock implementation meeting documented properties; lock state is compact and bit-packed, so mask math matters.
