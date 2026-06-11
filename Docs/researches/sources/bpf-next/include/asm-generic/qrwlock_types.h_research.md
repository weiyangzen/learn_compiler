# Research: sources/bpf-next/include/asm-generic/qrwlock_types.h

Source group: `group-003712-5975078febf7`
Grouped report: `Docs/researches/groups/group-003712-5975078febf7_research.md`

## `sources/bpf-next/include/asm-generic/qrwlock_types.h`
- Purpose: storage layout for queued rwlocks.
- Key symbols: `arch_rwlock_t` union of `atomic_t cnts` with endian-sensitive byte view exposing `wlocked`, plus `wait_lock`; `__ARCH_RW_LOCK_UNLOCKED`.
- Dependencies/integration: used by `qrwlock.h` and spinlock types.
- Risks/study notes: endian-specific byte layout is part of the algorithm contract with `queued_write_unlock()` and related code.
