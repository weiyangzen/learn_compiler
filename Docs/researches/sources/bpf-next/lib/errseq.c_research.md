# Research: sources/bpf-next/lib/errseq.c

Source group: `group-003969-4b80db46995d`
Grouped report: `Docs/researches/groups/group-003969-4b80db46995d_research.md`

## `sources/bpf-next/lib/errseq.c`
- Purpose: lockless error-sequence primitive that lets many readers detect whether a new error has appeared since a prior sample.
- Important symbols/config: bit layout macros `ERRSEQ_SHIFT`, `ERRSEQ_SEEN`, `ERRSEQ_CTR_INC`; public API `errseq_set()`, `errseq_sample()`, `errseq_check()`, `errseq_check_and_advance()`.
- Dependencies/integration: uses `cmpxchg`, `READ_ONCE`, and `MAX_ERRNO`; the low bits hold the encoded errno and upper bits hold a sequence counter.
- Risks/study notes: the counter space is intentionally small and can collide under very frequent updates; shared `since` state is not synchronized here, so callers must lock that separately; `errseq_sample()` hides unseen old errors from new subscribers by returning `0`.
