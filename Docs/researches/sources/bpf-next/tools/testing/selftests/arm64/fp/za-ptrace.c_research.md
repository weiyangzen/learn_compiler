# Research: sources/bpf-next/tools/testing/selftests/arm64/fp/za-ptrace.c

Source group: `group-004574-ac75d57671a8`
Grouped report: `Docs/researches/groups/group-004574-ac75d57671a8_research.md`

## `sources/bpf-next/tools/testing/selftests/arm64/fp/za-ptrace.c`
- Purpose: focused ptrace test for ZA regset, VL setting, ZA-disabled header-only reads, and ZA payload round-trips.
- Important symbols: `get_za()/set_za()`, `ptrace_set_get_vl`, `ptrace_set_no_data`, `ptrace_set_get_data`.
- Dependencies: `NT_ARM_ZA`, SME `prctl`, sigcontext ZA macros, `kselftest`.
- Integration role: dedicated ZA ABI checker, narrower than `fp-ptrace.c`.
- Risks/study notes: likely bug in `ksft_test_result(new_za->vl = prctl_vl, ...)` using assignment rather than comparison, which mutates the readback and weakens the check.
