# Research: sources/bpf-next/tools/testing/selftests/openat2/rename_attack_test.c

Source group: `group-004658-05f06d9faf78`
Grouped report: `Docs/researches/groups/group-004658-05f06d9faf78_research.md`

## `sources/bpf-next/tools/testing/selftests/openat2/rename_attack_test.c`
Purpose: races `renameat2(RENAME_EXCHANGE)` against deep path resolution to verify `RESOLVE_BENEATH` and `RESOLVE_IN_ROOT` resist rename-based escape attacks. Important symbols: `setup_testdir()`, `spawn_attack()`, `test_rename_attack()`, `ROUNDS 400000`, and fallback to `openat()` when `openat2` is unsupported. Dependencies/integration: depends on helpers’ negative-errno wrappers, `fdequal()` path validation, `prctl(PR_SET_PDEATHSIG)`, and repeated kernel namespace/path resolution behavior. Risks/study notes: this is probabilistic stress, so nonzero `EAGAIN`/`EXDEV` counts are expected but any “escape” is a hard failure; cleanup is minimal and assumes temp dirs under `/tmp`.
