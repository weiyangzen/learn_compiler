# Research: sources/bpf-next/tools/testing/selftests/arm64/signal/testcases/gcs_prot_none_fault.c

Source group: `group-004575-ab065153c9b9`
Grouped report: `Docs/researches/groups/group-004575-ab065153c9b9_research.md`

## `sources/bpf-next/tools/testing/selftests/arm64/signal/testcases/gcs_prot_none_fault.c`
- Purpose/role: verifies that a mapped GCS page faults on read after `mprotect(PROT_NONE)`.
- Key symbols/deps/risks: `alloc_gcs()` calls `map_shadow_stack` via raw syscall; trigger reads once, applies `mprotect(PROT_NONE)`, sets `post_mprotect`, then reads again expecting SIGSEGV. Study note: `post_mprotect` distinguishes expected fault phase from early setup faults.
