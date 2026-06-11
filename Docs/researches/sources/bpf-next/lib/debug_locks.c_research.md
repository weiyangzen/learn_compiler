# Research: sources/bpf-next/lib/debug_locks.c

Source group: `group-003968-70edf319f575`
Grouped report: `Docs/researches/groups/group-003968-70edf319f575_research.md`

## `sources/bpf-next/lib/debug_locks.c`
- Purpose: global switchboard for kernel lock-debugging suppression after the first detected bug.
- Important symbols: `debug_locks`, `debug_locks_silent`, and `debug_locks_off()`.
- Dependencies/configuration: includes debug-lock, spinlock, mutex, rwsem, and export headers; `debug_locks_off()` relies on `__debug_locks_off()` and `console_verbose()`.
- Integration role: once a lock bug is detected elsewhere, this file centralizes “report first failure, then stop spamming” behavior; variables are GPL-exported for other debugging code.
- Risks/study notes: `debug_locks_off()` returning `1` is tied to console verbosity behavior when not silent; state is global and intentionally coarse-grained.
