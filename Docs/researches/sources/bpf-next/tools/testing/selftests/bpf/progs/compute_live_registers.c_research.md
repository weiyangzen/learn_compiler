# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/compute_live_registers.c

Source group: `group-004592-646af1835029`
Grouped report: `Docs/researches/groups/group-004592-646af1835029_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/compute_live_registers.c`
Purpose: verifier liveness regression corpus, implemented as many `SEC("socket")`/fentry-style `__naked` assembly programs with expected verifier log fragments in `__msg`. Key symbols: `test_map`, `arena`, helper subprog `aux1()`, retention stub `kfunc_root()`, and feature-guarded cases for stores, acquire/release atomics, `gotol`, `addr_space_cast`, and `gotox`; integration is with verifier selftests that compare exact instruction/log behavior, so risks are brittleness to opcode encoding, log format, arch guards, and kernel feature availability.
