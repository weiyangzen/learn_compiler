# Research: sources/bpf-next/tools/testing/selftests/arm64/signal/testcases/gcs_write_fault.c

Source group: `group-004575-ab065153c9b9`
Grouped report: `Docs/researches/groups/group-004575-ab065153c9b9_research.md`

## `sources/bpf-next/tools/testing/selftests/arm64/signal/testcases/gcs_write_fault.c`
- Purpose/role: checks that ordinary writes to a GCS page fault.
- Key symbols/deps/risks: shares `map_shadow_stack` allocation pattern with the previous test; trigger first reads then performs `gcs_page[0] = EINVAL`, expecting SIGSEGV. Integration role is access-protection validation for shadow-stack pages.
