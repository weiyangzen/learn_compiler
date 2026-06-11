# Research: sources/bpf-next/include/trace/events/tsm_mr.h

Source group: `group-003860-4d36496ba33d`
Grouped report: `Docs/researches/groups/group-003860-4d36496ba33d_research.md`

## `sources/bpf-next/include/trace/events/tsm_mr.h`
- Purpose: traces Trusted Security Module measurement-register reads, refreshes, and writes.
- Important symbols/config: uses `__string` for measurement register name and hash algorithm label, and `__dynamic_array` for measurement bytes; `TSM_MR_F_NOHASH` switches printed label from algorithm name to literal `"data"`.
- Dependencies/integration: depends on `struct tsm_measurement_register` and `hash_algo_name[]`; designed for inspection of measured data flows rather than performance metrics.
- Risks/study notes: measurement bytes are copied in full into trace buffers, so event size scales with `mr_size`; that is useful diagnostically but can be expensive and sensitive.
