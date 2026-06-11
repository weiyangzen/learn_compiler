# Research: sources/bpf-next/drivers/md/dm-table.c

Source group: `group-002082-3a4c0c2c6b99`
Grouped report: `Docs/researches/groups/group-002082-3a4c0c2c6b99_research.md`

## `sources/bpf-next/drivers/md/dm-table.c`
- Purpose: DM table construction and validation core: target list management, device reference management, btree indexing, queue-limit calculation, mempool allocation, table typing, suspend/resume dispatch, and crypto-profile aggregation.
- Important symbols: `dm_table_create()`, `dm_table_add_target()`, `dm_table_complete()`, and `dm_table_destroy()` define the lifecycle. Indexing uses a cacheline-sized fixed fanout btree over `t->highs`. `dm_get_device()`/`dm_put_device()` manage per-table device references with mode upgrades.
- Table typing: `dm_table_determine_type()` classifies tables as bio-based, dax-bio-based, or request-based, enforcing constraints such as immutable singleton targets and request-stackable underlying queues for request-based mode.
- Resource setup: `dm_table_alloc_md_mempools()` chooses bioset layout differently for request-based vs bio-based tables, including `struct dm_rq_clone_bio_info` front padding or per-I/O front padding for `dm_target_io`/`dm_io`.
- Validation/integration: queue limits are stacked across targets and devices in `dm_calculate_queue_limits()` and finalized in `dm_table_set_restrictions()`, including discard/write-zeroes/secure-erase/flush/nowait/DAX/zoned/atomic-write/crypto capability propagation.
- Message parsing helpers: `dm_split_args()`, `dm_read_arg()`, `dm_read_arg_group()`, `dm_shift_arg()`, `dm_consume_args()` are shared infrastructure for target constructors and message parsers.
- Risks: this file encodes many global invariants. Misclassified table type, incorrect queue-limit stacking, or mismatched target/device capabilities can silently break higher layers. The crypto-profile path is especially subtle because new tables may not become more restrictive than the live queue.
- Study notes: this is the main integration point tying targets, queues, mempools, and `mapped_device` together; many target files depend on its helper contracts.
