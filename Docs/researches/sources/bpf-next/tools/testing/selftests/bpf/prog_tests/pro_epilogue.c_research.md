# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/pro_epilogue.c

Source group: `group-004584-f63e87fa8ca4`
Grouped report: `Docs/researches/groups/group-004584-f63e87fa8ca4_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/pro_epilogue.c`
- Purpose: top-level test entry for epilogue patching features, plus a focused tail-call epilogue behavior test.
- Key symbols/config: `test_tailcall()` loads `epilogue_tailcall`, attaches struct_ops via `bpf_map__attach_struct_ops()`, runs `syscall_epilogue_tailcall`, and expects `args.a == 10001` and doubled retval to prove only the callee epilogue ran.
- Dependencies/integration: multiple skeletons (`pro_epilogue`, `epilogue_exit`, `pro_epilogue_with_kfunc`, etc.), struct_ops attach, and `bpf_prog_test_run_opts()` with custom `ctx_in`.
- Risks/study notes: assertions encode subtle compiler/patching semantics around tail calls and epilogues; this file is a good map of scenarios but not their implementation details.
