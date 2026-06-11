# Research: sources/bpf-next/include/linux/sbitmap.h

Source group: `group-003809-beafd5398091`
Grouped report: `Docs/researches/groups/group-003809-beafd5398091_research.md`

## `sources/bpf-next/include/linux/sbitmap.h`
Purpose: scalable bitmap and waitable bitmap-queue API used for high-contention resource/tag allocation. It separates `word` and `cleared` masks per cacheline in `struct sbitmap_word`, and layers wake batching / rolling wait queues on top via `struct sbitmap_queue`.
Key symbols: `sbitmap_init_node()`, `sbitmap_get()/put()`, deferred free via `sbitmap_deferred_clear_bit()`, queue alloc/free APIs, shallow allocation, batch allocation, and wait helpers (`sbitmap_prepare_to_wait()`, `sbitmap_finish_wait()`). Dependencies are core atomic/bitops/percpu/spinlock/waitqueue facilities and `seq_file` for debug dumps.
Integration / risks / study notes: this header is heavily concurrency-sensitive; ordering comments around `sbitmap_get`, `set_current_state`, wake batching, and per-CPU `alloc_hint` matter. The “deferred clear” design means a free does not immediately clear `->word`, so users must respect paired queue clear/deferred-clear paths or risk missed availability and wakeup anomalies.
