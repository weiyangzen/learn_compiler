# Research: sources/bpf-next/include/linux/blk-integrity.h

Source group: `group-003745-110178ceac2f`
Grouped report: `Docs/researches/groups/group-003745-110178ceac2f_research.md`

## `sources/bpf-next/include/linux/blk-integrity.h`
Purpose: block integrity metadata API for T10 PI / metadata-capable devices, with helpers for request mapping and integrity action selection.

Important symbols/configuration: integrity flags enum (`BLK_INTEGRITY_*`), capability query helpers (`blk_integrity_queue_supports_integrity`, `blk_get_integrity`, `bdev_get_integrity`, `queue_max_integrity_segments`), sizing helpers (`bio_integrity_intervals`, `bio_integrity_bytes`), request predicates (`blk_integrity_rq`, `rq_integrity_vec`), and action selection (`bio_integrity_action()` via `__bio_integrity_action`). Most functionality is gated by `CONFIG_BLK_DEV_INTEGRITY`; stubs return neutral failures otherwise.

Dependencies: `blk-mq.h`, `bio-integrity.h`, `blk-mq-dma.h`, request/block-device types.

Integration role: ties queue limits’ `integrity` descriptor to request preparation, SG/DMA mapping, and user metadata plumbing.

Risks: feature-disabled stubs often return success-like zero values, so callers must reason carefully about whether “0” means unsupported or empty. `bio_integrity_action()` only acts if the disk advertises integrity and the bio lacks its own integrity payload; this subtle gate matters for stacked drivers.

Study notes: `interval_exp - 9` in `bio_integrity_intervals()` reflects conversion from 512-byte sectors to device integrity interval size; that is a useful detail when tracing metadata sizing.
