# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/mem_rdonly_untrusted.c

Source group: `group-004583-bba6b4df3746`
Grouped report: `Docs/researches/groups/group-004583-bba6b4df3746_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/mem_rdonly_untrusted.c`
- Purpose: wrapper entry for the `mem_rdonly_untrusted` suite.
- Important symbols/config: `test_mem_rdonly_untrusted()` only calls `RUN_TESTS(mem_rdonly_untrusted)`.
- Dependencies/integration: delegates entirely to generated subtests from `mem_rdonly_untrusted.skel.h`.
- Risks/study notes: no host-side detail beyond suite execution.
