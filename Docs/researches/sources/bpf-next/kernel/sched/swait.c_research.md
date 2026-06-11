# Research: sources/bpf-next/kernel/sched/swait.c

Source group: `group-003935-70fcd4a5fcaa`
Grouped report: `Docs/researches/groups/group-003935-70fcd4a5fcaa_research.md`

## `sources/bpf-next/kernel/sched/swait.c`
- Purpose: implements simple wait queues (`swait`) with lighter-weight semantics than full wait queues.
- Important symbols/configuration:
  - Initialization: `__init_swait_queue_head()`.
  - Wake paths: `swake_up_locked()`, `swake_up_all_locked()`, `swake_up_one()`, `swake_up_all()`.
  - Sleep preparation: `__prepare_to_swait()`, `prepare_to_swait_exclusive()`, `prepare_to_swait_event()`.
  - Finish paths: `__finish_swait()`, `finish_swait()`.
- Dependencies: uses `sched.h`, raw spinlocks, linked lists, `try_to_wake_up()`, `wake_up_state()`, and task state helpers.
- Integration role:
  - Basic wait/wake primitive reused by scheduler-adjacent code such as completions and internal blocking paths.
  - Exports several symbols for broader kernel use.
- Risks:
  - Correctness depends on queue lock discipline and list state checks (`list_empty`, `list_empty_careful`, `list_del_init`).
  - `swake_up_all()` intentionally drops and reacquires IRQ-disabled locking between wakeups to bound hold time; callers must not assume the list remains stable without the lock.
  - `prepare_to_swait_event()` explicitly handles signal races by removing the waiter before returning `-ERESTARTSYS`.
- Study notes:
  - The distinction between `_locked`, single-wake, and all-wake variants is the main thing to track.
  - Compare `__finish_swait()` vs `finish_swait()` to see the lockless-fast vs synchronized cleanup split.
