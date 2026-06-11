# Research: sources/bpf-next/tools/testing/selftests/arm64/signal/testcases/gcs_frame.c

Source group: `group-004575-ab065153c9b9`
Grouped report: `Docs/researches/groups/group-004575-ab065153c9b9_research.md`

## `sources/bpf-next/tools/testing/selftests/arm64/signal/testcases/gcs_frame.c`
- Purpose/role: inspects the `GCS_MAGIC` record in a grabbed signal frame and checks that reported GCS state matches current kernel-reported status and expected `GCSPR_EL0`.
- Key symbols/deps/risks: uses `prctl(PR_GET_SHADOW_STACK_STATUS)`, `get_gcspr_el0()`, then `get_header(..., GCS_MAGIC, ...)`; also verifies the signal restore token was consumed from the live GCS memory. Integration role is direct ABI validation of GCS signal-frame contents.
