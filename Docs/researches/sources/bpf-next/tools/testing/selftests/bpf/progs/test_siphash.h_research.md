# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_siphash.h

Source group: `group-004596-53895209969d`
Grouped report: `Docs/researches/groups/group-004596-53895209969d_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_siphash.h`
Header-only siphash implementation for BPF-side testing. Important macros are `SIPHASH_PERMUTATION`, `PREAMBLE`, `POSTAMBLE`, and function `siphash_2u64()`. It exists as reusable hashing logic and codegen/verifier workload for 64-bit arithmetic-heavy helper-free code.
