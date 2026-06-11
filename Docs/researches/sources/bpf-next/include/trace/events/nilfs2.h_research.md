# Research: sources/bpf-next/include/trace/events/nilfs2.h

Source group: `group-003858-9da4b32a80a5`
Grouped report: `Docs/researches/groups/group-003858-9da4b32a80a5_research.md`

## `sources/bpf-next/include/trace/events/nilfs2.h`
Purpose: trace NILFS2 segment collection, transaction, segment-usage, and metadata-block activity. Important symbols/configuration: `show_collection_stage()` maps `NILFS_ST_*`, local enum `nilfs2_transaction_transition_state` defines transaction phases, and `nilfs2_mdt_submit_block` uses `__field_struct(enum req_op, mode)` specifically to avoid signedness handling on the bitwise `req_op` type. Dependencies: `linux/tracepoint.h`, `struct nilfs_sc_info`, `struct nilfs_transaction_info`, inode/superblock types, and request-op definitions. Integration role: exports detailed filesystem state transitions and block operations to ftrace/perf/BPF. Risks/study notes: event payloads expose raw pointers, and the enum/string vocabulary is effectively tooling ABI for NILFS2 trace consumers.
