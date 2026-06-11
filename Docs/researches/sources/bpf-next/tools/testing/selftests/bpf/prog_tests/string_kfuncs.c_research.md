# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/string_kfuncs.c

Source group: `group-004586-174f04963e91`
Grouped report: `Docs/researches/groups/group-004586-174f04963e91_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/string_kfuncs.c`
- Purpose: validates string-related kfunc behavior, especially “too long” failure handling across many APIs.
- Important symbols: `test_cases[]` names the exercised primitives; `run_too_long_tests()` loads a failure skeleton, fills `long_str` with `'a'`, locates per-test programs by name, runs them, and expects `-E2BIG`.
- Dependencies: success/failure skeletons `string_kfuncs_success.skel.h`, `string_kfuncs_failure1/2.skel.h`, plus `RUN_TESTS` for the first two groups.
- Integration role: combines generic skeleton-driven suites with one explicit per-program runtime loop for buffer-length limits.
- Risks/study notes: program-name construction is stringly typed; all “too long” cases share one mutated BSS buffer, so tests are not isolated by object reload.
