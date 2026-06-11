# Research: sources/bpf-next/lib/is_single_threaded.c

Source group: `group-003975-9a06bab82bd1`
Grouped report: `Docs/researches/groups/group-003975-9a06bab82bd1_research.md`

## `sources/bpf-next/lib/is_single_threaded.c`
- Purpose: answer whether `current` is effectively the sole user of its `mm`.
- Important symbols/config: `current_is_single_threaded()` first checks `signal->live`, then fast-paths on `mm->mm_users == 1`, otherwise scans all processes/threads under RCU.
- Dependencies: scheduler task/signal/mm headers, `for_each_process`, `for_each_thread`, memory barriers.
- Integration role: shared helper for code that needs stronger-than-thread-group checks around `mm` exclusivity.
- Risks: intentionally broader than thread-group membership; it rejects shared-`mm` CLONE_VM users in other thread groups. The scan relies on subtle `smp_rmb()` handling for exiting `mm == NULL` threads.
- Study notes: kernel threads and the current task’s group leader are skipped during the global scan.
