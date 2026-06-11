# Research: sources/bpf-next/drivers/md/dm-vdo/indexer/funnel-requestqueue.h

Source group: `group-002086-4783109cb45f`
Grouped report: `Docs/researches/groups/group-002086-4783109cb45f_research.md`

## `sources/bpf-next/drivers/md/dm-vdo/indexer/funnel-requestqueue.h`
Purpose: public API for the adaptive UDS request queue. Important symbols: opaque `struct uds_request_queue`, processor callback typedef, and create/enqueue/finish functions. Dependencies/integration: sits at the indexer layer via `indexer.h` types rather than generic VDO completions. Risks/study notes: API surface is intentionally minimal; behavior details like batching and retry prioritization live entirely in the implementation.
