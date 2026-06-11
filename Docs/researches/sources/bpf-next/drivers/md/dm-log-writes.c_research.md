# Research: sources/bpf-next/drivers/md/dm-log-writes.c

Source group: `group-002080-9bacbc7e24f8`
Grouped report: `Docs/researches/groups/group-002080-9bacbc7e24f8_research.md`

## `sources/bpf-next/drivers/md/dm-log-writes.c`
- Purpose: DM target `"log-writes"` that mirrors write ordering into a separate log device for replay/consistency analysis, including flush/FUA/discard and user-injected marks.
- Important symbols: on-disk ABI is `log_write_super` plus per-entry `log_write_entry`; runtime state in `struct log_writes_c`; deferred log objects in `struct pending_block`; worker thread `log_writes_kthread()` serializes log writes and periodic super updates.
- Behavior/integration: `log_writes_map()` clones write payloads into private pages before remapping to the real device, tracks flush/FUA/discard/meta flags, and `normal_end_io()` moves completed writes into either `unflushed_blocks` or `logging_blocks`; message `"mark <data>"` injects metadata-only entries.
- Risks/study notes: correctness depends on preserving completion order rather than submission order, which explains the split between unflushed/logging queues and the special treatment of flush/FUA. Memory pressure or log-device write failures permanently disable logging. DAX passthrough exists, but the real complexity is around page copying, sector accounting, and thread/waitqueue shutdown.
