# Research: sources/bpf-next/include/asm-generic/qspinlock_types.h

Source group: `group-003712-5975078febf7`
Grouped report: `Docs/researches/groups/group-003712-5975078febf7_research.md`

## `sources/bpf-next/include/asm-generic/qspinlock_types.h`
- Purpose: packed lock-word layout for queued spinlocks.
- Key symbols: `arch_spinlock_t` union exposing `val`, `locked`, `pending`, `tail`, plus masks/offsets `_Q_*` and `__ARCH_SPIN_LOCK_UNLOCKED`.
- Dependencies/integration: foundational data layout for qspinlock algorithm and BTF/debug tools.
- Risks/study notes: layout depends on endianness and `CONFIG_NR_CPUS`; these bitfields are effectively ABI between fast path and slow path.
