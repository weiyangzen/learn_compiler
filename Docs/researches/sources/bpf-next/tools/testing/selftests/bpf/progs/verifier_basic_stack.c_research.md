# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_basic_stack.c

Source group: `group-004598-3db81ea40a04`
Grouped report: `Docs/researches/groups/group-004598-3db81ea40a04_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_basic_stack.c`
Purpose: core verifier stack-safety regression tests. Important symbols: `map_hash_8b` and naked programs for out-of-bounds stack writes, uninitialized stack reads, invalid FP arithmetic, and misaligned stack access. Dependencies/integration: uses `bpf_map_lookup_elem()` in some cases to force stack-key reads. Risks/study: foundational verifier behavior; especially note subtraction from `r10` into another register vs direct `r10 - imm` access.
