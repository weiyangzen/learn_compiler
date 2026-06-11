# Research: sources/bpf-next/include/linux/lwq.h

Source group: `group-003771-6649783570b4`
Grouped report: `Docs/researches/groups/group-003771-6649783570b4_research.md`

## `sources/bpf-next/include/linux/lwq.h`
- Purpose: lightweight single-linked queue built on `llist`, with lockless enqueue from any context and locked dequeue from process context.
- Important symbols: `struct lwq_node`, `struct lwq`, `lwq_init`, `lwq_empty`, `lwq_dequeue`, `lwq_dequeue_all`, `lwq_for_each_safe`, `lwq_enqueue`, `lwq_enqueue_batch`.
- Dependencies/integration: combines `llist` for producer-side insertion with a spinlock-protected ready list for consumer-side ordering.
- Risks/study notes: queue order is repaired with `llist_reverse_order()` on batched enqueue/dequeue paths to preserve oldest-first semantics; dequeue is intentionally single-context due to the integrated spinlock model.
