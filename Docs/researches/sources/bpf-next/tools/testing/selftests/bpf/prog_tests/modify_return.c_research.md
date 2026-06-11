# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/modify_return.c

Source group: `group-004583-bba6b4df3746`
Grouped report: `Docs/researches/groups/group-004583-bba6b4df3746_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/modify_return.c`
- Purpose: tests fmod_ret-style return modification, side effects, and companion fentry/fexit observation.
- Important symbols/config: `run_test()` writes `input_retval` and `test_pid` into `.bss`, attaches, test-runs `fmod_ret_test`, decodes returned packed value into `side_effect` and `ret` via `UPPER/LOWER`, and checks multiple `.bss` counters for both primary and secondary handlers.
- Dependencies/integration: uses `modify_return.skel.h` and `bpf_prog_test_run_opts()` as the trigger.
- Risks/study notes: clear example of validating both modified return path and hook-chain execution ordering with minimal host logic.
