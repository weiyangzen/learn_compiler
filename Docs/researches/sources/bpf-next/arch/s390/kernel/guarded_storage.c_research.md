# Research: sources/bpf-next/arch/s390/kernel/guarded_storage.c

Source group: `group-000867-903049a48928`
Grouped report: `Docs/researches/groups/group-000867-903049a48928_research.md`

## `sources/bpf-next/arch/s390/kernel/guarded_storage.c`
- Implements the `s390_guarded_storage` syscall and per-thread guarded-storage lifecycle: enable/disable, set/clear broadcast control blocks, load pending broadcast state, and notify sibling threads.
- Dependencies include CPU feature gating, GS control-block load helpers, thread flags, and `entry.h`; integration role is architecture-specific task state management. Visible risk: `gs_broadcast()` only calls `kick_process()` when `test_and_set_tsk_thread_flag()` reports the flag was already set, which looks suspicious for waking newly marked siblings.
