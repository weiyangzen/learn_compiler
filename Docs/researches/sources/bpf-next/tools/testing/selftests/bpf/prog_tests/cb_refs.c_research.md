# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/cb_refs.c

Source group: `group-004580-a8af681ccda6`
Grouped report: `Docs/researches/groups/group-004580-a8af681ccda6_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/cb_refs.c`
Purpose: negative verifier tests for callback reference tracking and release semantics.

Important symbols/configuration: `cb_refs_tests[]` maps program names to expected verifier substrings. The harness opens the skeleton with a large kernel log buffer, enables exactly one target program, expects `cb_refs__load()` to fail, then checks `log_buf` contains the expected message.

Dependencies/integration: uses `cb_refs.skel.h`, `bpf_object_open_opts.kernel_log_*`, and `bpf_prog_test_run_opts` only if load unexpectedly succeeds.

Risks: verifier log text is not a stable ABI; message wording changes can fail the test without semantic regression. Comments already acknowledge allocation-insn numbers may vary within a small set.

Study notes: this file is about verifier diagnostics as much as verifier rejection.
