# Research: sources/bpf-next/tools/testing/selftests/capabilities/Makefile

Source group: `group-004607-cdb5cbb25dd6`
Grouped report: `Docs/researches/groups/group-004607-cdb5cbb25dd6_research.md`

## `sources/bpf-next/tools/testing/selftests/capabilities/Makefile`
- Purpose: build rules for execve/capability transition tests.
- Important symbols: `validate_cap` is produced as a file helper, `test_execve` as the main binary; links `libcap-ng`, `librt`, and `libdl`.
- Dependencies: kernel headers and `cap-ng`.
- Integration role: ensures the helper binary exists beside the main orchestrator so exec-based capability transitions can be observed.
- Risks: external library dependency (`cap-ng`) is mandatory.
- Study notes: the split between helper and driver is essential because capability state must be checked post-`execve()` in a fresh image.
