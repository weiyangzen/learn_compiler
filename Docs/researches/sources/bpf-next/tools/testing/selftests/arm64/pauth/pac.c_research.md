# Research: sources/bpf-next/tools/testing/selftests/arm64/pauth/pac.c

Source group: `group-004575-ab065153c9b9`
Grouped report: `Docs/researches/groups/group-004575-ab065153c9b9_research.md`

## `sources/bpf-next/tools/testing/selftests/arm64/pauth/pac.c`
- Purpose/role: main PAUTH test harness covering corrupt PAC faulting, instruction-effect checks, key distinctness, key changes across `exec()`, and preservation across context switches.
- Key symbols/deps/risks: uses `TEST()`/`TEST_HARNESS_MAIN`, signal-based recovery via `sigsetjmp`, helper routines `sign_specific()`, `sign_all()`, `exec_sign_all()`, `n_same()`, `n_same_single_set()`. Visible risk: `n_same_single_set()` writes `vals[4]` when `nkeys >= 4`, which overruns the VLA when `nkeys == 4`.
