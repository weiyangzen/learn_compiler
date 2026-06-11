# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/test_strncmp.c

Source group: `group-004588-2d7aae2a85ac`
Grouped report: `Docs/researches/groups/group-004588-2d7aae2a85ac_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/test_strncmp.c`
- Purpose: tests BPF `strncmp` helper semantics and verifier rejection of invalid call patterns.
- Key symbols: `trigger_strncmp()` reads `skel->bss->cmp_ret`; `strncmp_full_str_cmp()` perturbs each byte relative to `rodata->target`; negative subtests autoload specific bad programs and expect load failure.
- Execution path: `test_strncmp_ret()` loads and attaches `do_strncmp`, sets `target_pid`, then covers empty string, identical string, non-null-terminated buffer, and byte-wise less-than/greater-than cases. Other subtests validate load rejection for non-const size, writable target, and non-null-terminated target.
- Dependencies/integration: depends on `strncmp_test.skel.h` with BPF globals `str`, `cmp_ret`, and constant target string in rodata.
- Risks/study notes: synchronization is again via tiny `usleep(1)`; test carefully separates runtime semantics from verifier-policy checks.
