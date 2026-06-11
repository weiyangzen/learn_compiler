# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/fmod_ret_freplace.c

Source group: `group-004592-646af1835029`
Grouped report: `Docs/researches/groups/group-004592-646af1835029_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/fmod_ret_freplace.c`
Purpose: small `fmod_ret` replacement test that overrides a target return value. Important symbols are volatile `test_fmod_ret` and `fmod_ret_test()` returning constant `120`; integration is modify-return attachment coverage, with trivial logic.
