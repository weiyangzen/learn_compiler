# Research: sources/bpf-next/tools/testing/selftests/arm64/signal/testcases/gcs_exception_fault.c

Source group: `group-004575-ab065153c9b9`
Grouped report: `Docs/researches/groups/group-004575-ab065153c9b9_research.md`

## `sources/bpf-next/tools/testing/selftests/arm64/signal/testcases/gcs_exception_fault.c`
- Purpose/role: tests that an invalid Guarded Control Stack operation generates `SIGSEGV` with `SEGV_CPERR`.
- Key symbols/deps/risks: inline `gcsss1()` emits a raw system instruction; trigger uses `get_gcspr_el0() - 8` to target an invalid slot. Study note: `sanity_disabled = true` avoids token-based assumptions because this is an exception-path test, not sigframe surgery.
