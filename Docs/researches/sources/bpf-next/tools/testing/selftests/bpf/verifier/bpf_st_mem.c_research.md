# Research: sources/bpf-next/tools/testing/selftests/bpf/verifier/bpf_st_mem.c

Source group: `group-004605-04f10a85e816`
Grouped report: `Docs/researches/groups/group-004605-04f10a85e816_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/verifier/bpf_st_mem.c`
- Purpose: verifier tests for immediate stores to stack via `BPF_ST_MEM`, especially zero-marking, range tracking, and sign tracking.
- Important symbols/config: cases prove that stored immediates can later constrain return-value range, including variable-offset zero writes and signed comparisons after reloading `-44`.
- Dependencies/integration: harness uses program types with constrained return ranges to make verifier precision observable.
- Risks/study notes: comments document a subtle verifier distinction between immediate zero stores and stack-zero liveness/marking behavior.
