# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/test_lsm.c

Source group: `group-004588-2d7aae2a85ac`
Grouped report: `Docs/researches/groups/group-004588-2d7aae2a85ac_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/test_lsm.c`
- Purpose: validates basic LSM BPF attachment, re-attach rejection, hook execution counts, helper copy behavior, and tail-call map update semantics.
- Key symbols: `stack_mprotect()` tries to mark stack executable; `exec_cmd()` runs `true`; `test_lsm()` checks `bprm_count`, `mprotect_count`, `copy_test`; `test_lsm_tailcall()` updates `jmp_table`.
- Execution path: `test_lsm_basic()` loads `lsm`, runs `test_lsm()` twice to confirm detach/re-attach works while double-attach of an already linked program fails; tailcall subtest loads `lsm_tailcall` and tests program-map updates, expecting first update path to fail and second to succeed per `CHECK_FAIL` usage.
- Dependencies/integration: relies on LSM-enabled kernel, companion skeletons, raw syscalls like `setdomainname`, and libbpf generic `bpf_program__attach()`.
- Risks/study notes: tailcall subtest is subtle because success/failure expectations are encoded through `CHECK_FAIL`; `exec_cmd()` returns raw child status, so `ASSERT_OK(err)` assumes normal zero exit.
