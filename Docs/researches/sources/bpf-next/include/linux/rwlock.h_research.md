# Research: sources/bpf-next/include/linux/rwlock.h

Source group: `group-003808-17c3880adc80`
Grouped report: `Docs/researches/groups/group-003808-17c3880adc80_research.md`

## `sources/bpf-next/include/linux/rwlock.h`
Purpose: generic rwlock API surface layered over arch or debug implementations, defining init macros and the user-facing read/write lock/unlock variants. Important symbols: `rwlock_init`, `read_lock`, `write_lock`, `*_irqsave`, `*_bh`, `read_trylock`, `write_trylock`, and `rwlock_is_contended`.
Dependencies/integration: must be included only from spinlock headers; delegates to `_raw_*` APIs and arch lock operations with lockdep annotations. Risks/study notes: debug vs non-debug paths differ materially; direct include is forbidden and enforced.
