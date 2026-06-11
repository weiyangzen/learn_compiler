# Research: sources/bpf-next/block/bio-integrity-auto.c

Source group: `group-000961-0f53238e2814`
Grouped report: `Docs/researches/groups/group-000961-0f53238e2814_research.md`

## `sources/bpf-next/block/bio-integrity-auto.c`
- Purpose: automatic generation and verification of protection information (PI) for bios that did not supply their own integrity metadata, so integrity-capable devices still get kernel-side checking.
- Important symbols/configuration: `bio_integrity_data` bundles the original `bio`, saved iterator, work item, inline `bio_integrity_payload`, and one `bio_vec`. `BIP_CHECK_FLAGS` controls whether verification/generation is meaningful. Initialization uses a dedicated slab, mempool, and the `kintegrityd` workqueue.
- Key logic: `bio_integrity_prep` allocates per-bio integrity state, attaches it, allocates the integrity buffer, optionally sets default checking flags, then either generates metadata for writes or saves the bio iterator for read verification. `__bio_integrity_endio` defers read verification to process context via workqueue and only completes the bio once verification finishes.
- Dependencies: generic integrity helpers from `blk-integrity.h`, T10 PI helpers, the block-layer `bio_endio` path, and kernel workqueue infrastructure.
- Integration role: this is a block-layer convenience path for “auto PI” handling, separate from explicit filesystem/user integrity payload setup. `bio_endio` will call into the integrity completion hook before final completion.
- Risks: read verification is asynchronous and mutates completion timing. `bio_integrity_finish` clears `bio->bi_integrity` and `REQ_INTEGRITY`, so callers must not expect the payload to survive post-completion. The workqueue is single-concurrency per-CPU-intensive/high-priority, which reduces contention but can still serialize heavy verify workloads.
- Study notes: pair this with `bio-integrity.c`; this file is mainly policy/orchestration, not checksum mechanics. The saved iterator is critical because the driver may have advanced the live bio iterator by completion time.
