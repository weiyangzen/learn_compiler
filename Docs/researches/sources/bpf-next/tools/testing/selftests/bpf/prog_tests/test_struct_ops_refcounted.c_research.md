# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/test_struct_ops_refcounted.c

Source group: `group-004588-2d7aae2a85ac`
Grouped report: `Docs/researches/groups/group-004588-2d7aae2a85ac_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/test_struct_ops_refcounted.c`
- Purpose: dispatches struct_ops refcounting tests and three negative verifier cases.
- Key symbols: `RUN_TESTS(struct_ops_refcounted)` and fail cases for ref leak, global subprog use, and tail call.
- Dependencies/integration: purely harness glue to companion skeleton objects.
- Risks/study notes: like other `RUN_TESTS` wrappers, this file is a coverage index rather than an implementation site.
