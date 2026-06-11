# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/core_retro.c

Source group: `group-004581-dbbdcbf6ce36`
Grouped report: `Docs/researches/groups/group-004581-dbbdcbf6ce36_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/core_retro.c`
- Purpose: small retroactive CO-RE test: load/attach skeleton, store expected TGID in `exp_tgid_map`, trigger once, read result from `results`, and assert the BPF side found the current PID.
- Dependencies/integration: uses `test_core_retro.skel.h` and direct map update/lookup helpers. Risks/study notes: straightforward harness; the interesting behavior is entirely in the BPF program’s retroactive lookup logic.
