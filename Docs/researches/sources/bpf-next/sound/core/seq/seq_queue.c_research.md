# Research: sources/bpf-next/sound/core/seq/seq_queue.c

Source group: `group-004211-55e3e133a505`
Grouped report: `Docs/researches/groups/group-004211-55e3e133a505_research.md`

## `sources/bpf-next/sound/core/seq/seq_queue.c`
- Purpose: global sequencer timing-queue manager, including allocation, ownership/permission checks, event enqueueing, timer control, queue dispatch, and cleanup on client exit.
- Important symbols: global `queue_list[]`, `snd_seq_queue_alloc()/delete()`, `queueptr()`, `snd_seq_enqueue_event()`, `snd_seq_check_queue()`, `snd_seq_queue_use()`, `snd_seq_control_queue()`, `snd_seq_queue_remove_cells()`.
- Dependencies: memory pools, priority queues, timers, client manager, FIFO/dispatch code, and proc info hooks.
- Integration role: each sequencer queue owns one timer plus separate tick/time priority queues; relative timestamps are converted to absolute on enqueue; timer events on the system timer port map into queue state transitions and broadcasts.
- Risks/study notes: dispatch work is capped by `MAX_CELL_PROCESSES_IN_QUEUE` to avoid unbounded drain in one pass; `check_lock`/`check_again` implements a non-reentrant queue pump; ownership checks distinguish persistent `locked` from transient kernel `klocked`.
