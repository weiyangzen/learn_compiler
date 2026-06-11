# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/fexit_test.c

Source group: `group-004581-dbbdcbf6ce36`
Grouped report: `Docs/researches/groups/group-004581-dbbdcbf6ce36_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/fexit_test.c`
- Purpose: mirrors `fentry_test.c` for fexit. `fexit_test_common()` verifies attach, duplicate attach rejection, test-run success, BSS counter updates, detach, and clean re-attach; `fexit_many_args()` covers argument marshalling on a module-triggered path.
- Dependencies/integration: uses `fexit_test.lskel.h`, `fexit_many_args.skel.h`, and `trigger_module_test_read(1)`. Risks/study notes: same structure as the fentry test, so it is useful for comparing entry/exit trampoline behavior.
