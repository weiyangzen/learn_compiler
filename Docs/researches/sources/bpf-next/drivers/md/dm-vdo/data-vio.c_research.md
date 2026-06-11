# Research: sources/bpf-next/drivers/md/dm-vdo/data-vio.c

Source group: `group-002084-7b022fff2d35`
Grouped report: `Docs/researches/groups/group-002084-7b022fff2d35_research.md`

## `sources/bpf-next/drivers/md/dm-vdo/data-vio.c`
- Purpose: implements pooled request objects for user bios and drives the main read/write/discard pipeline, including logical locking, compression/dedupe preparation, allocation, data IO, metadata updates, and cleanup/recycling.
- Important symbols/configuration: data-vio pool machinery (`struct limiter`, `struct data_vio_pool`, `make_data_vio_pool`, `vdo_launch_bio`, `process_release_callback`), logical-lock entry (`attempt_logical_block_lock`), request launch/reset (`launch_bio`, `launch_data_vio`), read path (`read_block`, `complete_read`, `complete_zero_read`), write path (`allocate_block`, `acknowledge_write_callback`, `write_data_vio`, `update_metadata_for_data_vio_write`, `journal_remapping`, `update_block_map`), compression state machine (`advance_data_vio_compression_stage`, `cancel_data_vio_compression`, `launch_compress_data_vio`), and cleanup (`complete_data_vio`, `perform_cleanup_stage`).
- Dependencies visible here: `block-map`, `logical-zone`, `physical-zone`, recovery journal, packer/dedupe/hash subsystems, LZ4, BIO helpers, funnel queueing, and completion/thread routing.
- Integration role: this is the orchestrator for external IO. It acquires logical ownership of an LBN, asks `block-map` to find/fetch the mapping, submits data IO, records journal/reference-count changes, and finally releases all locks/resources back to the pool.
- Risks: highly stateful and cross-thread. Correctness depends on careful lock transfer (`lbn_operations`, wait queues), atomic compression-status transitions, and synchronized rendezvous between increment/decrement reference-count completions. Partial discard/write handling adds extra branches where acknowledged bios and remaining internal work diverge.
- Study notes: separate the code into three layers when reading: pool/resource management, logical request state machine, and data/metadata IO callbacks. The write flow is especially easier to follow from `continue_data_vio_with_block_map_slot()` forward.
