# Research: sources/bpf-next/include/linux/blk-mq.h

Source group: `group-003745-110178ceac2f`
Grouped report: `Docs/researches/groups/group-003745-110178ceac2f_research.md`

## `sources/bpf-next/include/linux/blk-mq.h`
Purpose: primary blk-mq interface definition: request object layout, hardware/software queue structures, tag sets, driver callback table, queue control APIs, and many request iteration/access helpers.

Important symbols/configuration: `struct request` is the core I/O command object with queue linkage, op/flags, sector/data cursors, bio chain, accounting, crypto/integrity-related fields, scheduler/private unions, and completion hook. `struct blk_mq_hw_ctx` models a hardware dispatch queue; `struct blk_mq_tag_set` describes shared driver queue topology/resources; `struct blk_mq_ops` is the driver callback vtable (`queue_rq`, `commit_rqs`, `init_hctx`, `init_request`, `timeout`, `poll`, etc.). Request flags (`RQF_*`), hardware queue state flags (`BLK_MQ_S_*`), allocation flags (`BLK_MQ_REQ_*`), and many inline helpers (`req_op`, `rq_dma_dir`, list ops, completion batching, PDU conversions, request iterators, sector/byte accessors) define most call-site behavior.

Dependencies: heavy dependency hub over `blkdev.h`, `blk_types.h`, `sbitmap`, `scatterlist`, `srcu`, `rwsem`, scheduler support, crypto/integrity via transitive includes.

Integration role: this is the contract between the generic block layer and blk-mq-capable drivers. Most queue lifetime, dispatch, timeout, completion, mapping, freeze/quiesce, and tag allocation flows are declared here.

Risks: `struct request` comment explicitly warns that layout changes require updates in initialization code elsewhere. Multiple unions reuse memory based on request lifecycle assumptions; misuse of `special_vec`, `hash`, `ipi_list`, or scheduler fields outside their phase is dangerous. Completion batching only applies under strict conditions (`no end_io`, no scheduler tags, no error for non-passthrough). Freeze/quiesce and tagset update APIs imply subtle concurrency rules.

Study notes: read this as three layers: object model (`request`, `hctx`, `tag_set`), driver contract (`blk_mq_ops`), then helper API surface. The inline helpers often encode block-layer invariants more clearly than comments elsewhere.
