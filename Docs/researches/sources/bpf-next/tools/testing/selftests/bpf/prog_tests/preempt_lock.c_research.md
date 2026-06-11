# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/preempt_lock.c

Source group: `group-004584-f63e87fa8ca4`
Grouped report: `Docs/researches/groups/group-004584-f63e87fa8ca4_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/preempt_lock.c`
- Purpose: dispatch wrapper for generated `preempt_lock` skeleton-based tests.
- Key symbols/config: `test_preempt_lock()` is just `RUN_TESTS(preempt_lock)`.
- Dependencies/integration: `preempt_lock.skel.h` and the selftest macro framework, which implies subtests and expectations live in the BPF-side test definition.
- Risks/study notes: almost all logic is hidden in the skeleton/BPF object, so this file is only a registration/integration shim.
