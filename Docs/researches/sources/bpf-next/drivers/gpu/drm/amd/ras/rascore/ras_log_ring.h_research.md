# Research: sources/bpf-next/drivers/gpu/drm/amd/ras/rascore/ras_log_ring.h

Source group: `group-001609-182bfb5ac1c4`
Grouped report: `Docs/researches/groups/group-001609-182bfb5ac1c4_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/ras/rascore/ras_log_ring.h`
Purpose: log-ring API and data structures for batched error records. Important symbols: `enum ras_log_event`, `struct ras_log_info`, `struct ras_log_batch_tag`, `RAS_LOG_SEQNO_TO_BATCH_IDX`, `MAX_RECORD_PER_BATCH`; integration role is shared schema between log creation, process flow, and CPER generation; study note: `seqno` encodes batch ID in the high bits and sub-sequence in the low 8 bits.
