# Research: sources/bpf-next/include/linux/papr_scm.h

Source group: `group-003795-c6a786e4fa55`
Grouped report: `Docs/researches/groups/group-003795-c6a786e4fa55_research.md`

## `sources/bpf-next/include/linux/papr_scm.h`
Purpose: constant definitions for PAPR SCM / persistent memory device health and status bitmaps. Important symbols are the `PAPR_PMEM_*` state bits, composite masks (`*_MASK`), and perf-stat eyecatcher/version constants. Dependencies are effectively none beyond preprocessor helpers; integration role is platform/driver shared encoding for health interpretation and event classification. Risks/study notes: bit layout is MSB-oriented (`1ULL << (63 - n)`), so consumers must preserve exact numbering and not reinterpret as dense low bits.
