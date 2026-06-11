# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/async_stack_depth.c

Source group: `group-004577-5767d2d0caf8`
Grouped report: `Docs/researches/groups/group-004577-5767d2d0caf8_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/async_stack_depth.c`
Thin wrapper invoking generated `RUN_TESTS(async_stack_depth)`. Purpose is simply to register/run the async stack depth test suite from its skeleton. No local logic beyond harness integration is visible here. Study note: behavior must be inferred from the generated skeleton/tests, not this file.
