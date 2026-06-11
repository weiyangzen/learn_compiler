# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/verifier.c

Source group: `group-004590-e88cb5a2d521`
Grouped report: `Docs/researches/groups/group-004590-e88cb5a2d521_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/verifier.c`
- Purpose: central dispatcher for a large verifier selftest suite, mostly by loading many generated skeleton byte blobs under reduced capabilities.
- Important symbols/config: `run_tests_aux()` drops `CAP_SYS_ADMIN`, installs an optional `pre_execution_cb`, then runs `test_loader__run_subtests`; `RUN(skel)` maps a skeleton name to its `__elf_bytes` factory; `init_test_val_map()` and its wrappers prepopulate maps for select tests.
- Dependencies/integration: depends on dozens of generated `verifier_*.skel.h` headers, `cap_helpers.h`, and `test_loader` infrastructure from `test_progs.h`; some tests use `RUN_TESTS(...)` instead of `RUN(...)`, implying skeleton-defined subtest metadata.
- Risks/study notes: this file is infrastructure-heavy, not verifier logic itself; the most important custom behavior is capability dropping and targeted map initialization for `verifier_array_access` and `verifier_value_ptr_arith`.
