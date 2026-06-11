# Research: sources/bpf-next/kernel/locking/Makefile

Source group: `group-003919-b36decb156e0`
Grouped report: `Docs/researches/groups/group-003919-b36decb156e0_research.md`

## `sources/bpf-next/kernel/locking/Makefile`
- Purpose/integration: build map for locking primitives and optional diagnostics under `kernel/locking/`.
- Key symbols/deps: base objects `mutex.o semaphore.o rwsem.o percpu-rwsem.o`; config-gated objects for lockdep, qspinlock, RT mutexes, torture tests, and `lock_events.o`; disables KCOV on directory and sanitizers/ftrace on selected files for correctness/perf.
- Risks/study notes: `lock_events.o` only exists with `CONFIG_LOCK_EVENT_COUNTS`; KASAN/KCSAN/ftrace exclusions around lockdep are deliberate to avoid recursive instrumentation.
