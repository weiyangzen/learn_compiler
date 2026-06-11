# Research: sources/bpf-next/drivers/ufs/core/ufs_trace_types.h

Source group: `group-003394-28fb31d78547`
Grouped report: `Docs/researches/groups/group-003394-28fb31d78547_research.md`

## `sources/bpf-next/drivers/ufs/core/ufs_trace_types.h`
- Purpose: shared enum definitions used by UFS tracepoints.
- Important symbols: `enum ufs_trace_str_t` and `enum ufs_trace_tsf_t`.
- Integration role: keeps tracepoint argument typing centralized and avoids duplicating enums in `ufs_trace.h`.
- Risks/study notes: small file, but changing enum order/value affects trace decoding because `ufs_trace.h` exports them to tracing userspace.
