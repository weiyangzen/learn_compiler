# Research: sources/bpf-next/include/linux/completion.h

Source group: `group-003750-ec59db889528`
Grouped report: `Docs/researches/groups/group-003750-ec59db889528_research.md`

## `sources/bpf-next/include/linux/completion.h`
Purpose: public interface for kernel completions, a wait/notify synchronization primitive built on `swait`.

- Important symbols: `struct completion { unsigned int done; struct swait_queue_head wait; }`, declaration/init macros (`DECLARE_COMPLETION`, `_ONSTACK`), `init_completion()`, `reinit_completion()`, wait APIs, `complete()`, `complete_all()`, `complete_on_current_cpu()`.
- Configuration: `CONFIG_LOCKDEP` changes on-stack initialization behavior/macros.
- Dependencies: requires `<linux/swait.h>` and implementation in `kernel/sched/completion.c`.
- Integration role: widely used one-shot or reusable synchronization between tasks/contexts without exposing lower-level waitqueue details.
- Risks: `reinit_completion()` only resets `done`, not waitqueue state; callers must respect lifecycle rules. `complete_all()` requires careful reuse via reinit.
- Study notes: this header intentionally keeps the primitive small and opaque; semantics live in the wait/complete functions, not the struct fields.
