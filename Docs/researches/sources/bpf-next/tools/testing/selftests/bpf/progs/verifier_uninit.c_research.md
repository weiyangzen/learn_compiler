# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_uninit.c

Source group: `group-004602-c6323a0418c9`
Grouped report: `Docs/researches/groups/group-004602-c6323a0418c9_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_uninit.c`
- Purpose: basic verifier failures for uninitialized or invalid register reads and missing `R0` initialization on exit.
- Key symbols: `read_uninitialized_register`, `read_invalid_register` using raw `BPF_MOV64_REG` with invalid source, and branch coverage test `before_exit_in_all_branches`.
- Dependencies/integration: uses `filter.h` raw instruction macros and `bpf_misc.h` failure annotations.
- Risks/study notes: foundational verifier safety checks; failure texts are short and stable, so this is a good sanity file for register-liveness rules.
