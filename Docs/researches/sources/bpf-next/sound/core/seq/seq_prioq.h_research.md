# Research: sources/bpf-next/sound/core/seq/seq_prioq.h

Source group: `group-004211-55e3e133a505`
Grouped report: `Docs/researches/groups/group-004211-55e3e133a505_research.md`

## `sources/bpf-next/sound/core/seq/seq_prioq.h`
- Purpose: declarations for the sequencer priority queue abstraction.
- Important symbols: `struct snd_seq_prioq { head, tail, cells, lock; }` and the enqueue/dequeue/remove APIs.
- Dependencies: `seq_memory.h` for the queued cell type.
- Integration role: narrow interface used by queue/timer code to store scheduled events by absolute tick or real time.
- Risks/study notes: the API exposes only cell-based operations, so ownership/freeing remains coupled to the memory-pool layer.
