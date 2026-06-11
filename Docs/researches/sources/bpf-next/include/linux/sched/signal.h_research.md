# Research: sources/bpf-next/include/linux/sched/signal.h

Source group: `group-003809-beafd5398091`
Grouped report: `Docs/researches/groups/group-003809-beafd5398091_research.md`

## `sources/bpf-next/include/linux/sched/signal.h`
Purpose: core signal/task-group state header tying together `task_struct`, `signal_struct`, `sighand_struct`, POSIX CPU timers, job control, and process/thread iteration helpers. It is the main signal-side companion to `sched.h`.
Key symbols: `struct sighand_struct`, `signal_struct`, `task_cputime_atomic`, many signal send/force APIs, wake/pending helpers (`signal_pending()`, `fatal_signal_pending()`, `signal_wake_up()`), sigmask restore helpers, altstack helpers, task/thread iteration macros, and rlimit/task-pid accessors.
Integration / risks / study notes: locking expectations are subtle; `sighand->siglock`, tasklist RCU rules, and jobctl interactions are all visible in comments and inline helpers. This header is rich in observable behavior, especially around pending-signal tests, stop/traced state transitions, and thread-group iteration safety.
