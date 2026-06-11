# Research: sources/bpf-next/tools/testing/selftests/arm64/signal/testcases/testcases.c

Source group: `group-004575-ab065153c9b9`
Grouped report: `Docs/researches/groups/group-004575-ab065153c9b9_research.md`

## `sources/bpf-next/tools/testing/selftests/arm64/signal/testcases/testcases.c`
- Purpose/role: validation library for walking and checking arm64 signal-frame reserved records, plus helpers for finding writable insertion points.
- Key symbols/deps/risks: `validate_reserved()` is the core parser handling FPSIMD/SVE/ZA/ZT/FPMR/GCS/EXTRA/POE/TPIDR2 records; `validate_*_context()` check record-specific invariants; `get_starting_head()` finds reclaimable space, optionally discarding `EXTRA_CONTEXT`. Integration role is essential for both positive validation and pre-flight sanity of adversarial fake frames.
