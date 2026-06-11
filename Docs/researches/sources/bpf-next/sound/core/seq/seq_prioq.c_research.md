# Research: sources/bpf-next/sound/core/seq/seq_prioq.c

Source group: `group-004211-55e3e133a505`
Grouped report: `Docs/researches/groups/group-004211-55e3e133a505_research.md`

## `sources/bpf-next/sound/core/seq/seq_prioq.c`
- Purpose: timestamp-ordered event queue implemented as a linked-list priority queue, with FIFO ordering for equal timestamps unless priority flag requests front insertion.
- Important symbols: `snd_seq_prioq_new()/delete()`, `snd_seq_prioq_cell_in()/cell_out()`, `snd_seq_prioq_avail()`, `snd_seq_prioq_leave()`, `snd_seq_prioq_remove_events()`, timestamp comparison helpers.
- Dependencies: sequencer timers for tick/real-time comparisons and event-cell memory management for freeing removed entries.
- Integration role: backing queue primitive for `snd_seq_queue`, separately instantiated for tick-based and real-time events.
- Risks/study notes: insertion/removal is `O(n)` and guarded only by a single spinlock; the `count = 10000` loop breaker is a corruption guard; in `prioq_remove_cells()`, removing the tail sets `f->tail = cell->next` (NULL) instead of the previous node, which is a visible tail-maintenance bug when the queue still contains earlier elements.
