# Research: sources/bpf-next/tools/testing/selftests/arm64/signal/test_signals_utils.h

Source group: `group-004575-ab065153c9b9`
Grouped report: `Docs/researches/groups/group-004575-ab065153c9b9_research.md`

## `sources/bpf-next/tools/testing/selftests/arm64/signal/test_signals_utils.h`
- Purpose/role: helper declarations/macros for the signal framework, including direct `prctl` syscall for GCS state, feature checks, and user-context capture.
- Key symbols/deps/risks: `gcs_set_state`, `get_gcspr_el0()`, `feats_ok()`, and `get_current_context()` which uses `brk #666` plus the SIGTRAP copy handler to obtain a kernel-populated `ucontext_t`. Study note: `get_current_context()` is the key mechanism behind most sigframe inspection tests.
