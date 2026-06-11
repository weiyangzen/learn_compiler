# Research: sources/bpf-next/include/vdso/helpers.h

Source group: `group-003888-7885ad20fb5e`
Grouped report: `Docs/researches/groups/group-003888-7885ad20fb5e_research.md`

## `sources/bpf-next/include/vdso/helpers.h`
Purpose: inline seqlock-style helpers for safe vDSO datapage reads/writes, including special handling for time namespaces. This is concurrency-critical glue: `vdso_read_begin*`, `vdso_read_retry`, and `vdso_write_*` rely on barriers and exact sequencing.
