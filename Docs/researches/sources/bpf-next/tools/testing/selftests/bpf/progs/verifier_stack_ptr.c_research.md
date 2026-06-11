# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_stack_ptr.c

Source group: `group-004601-16061e99738c`
Grouped report: `Docs/researches/groups/group-004601-16061e99738c_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_stack_ptr.c`
Purpose: classic stack-pointer arithmetic tests for alignment, bounds, mixed reg/immediate offsets, map storage of stack-derived bytes, and JIT-specific stack-size accounting with `may_goto`. Important symbols: `map_array_48b`, many `PTR_TO_STACK` load/store cases, explicit high/low bound probes, and conditional `__BPF_FEATURE_MAY_GOTO` tests. Dependencies/integration: validates generic verifier stack-range logic rather than a specific helper API. Risks/study notes: useful as the baseline mental model for frame-pointer math; note the distinction between outright invalid stack access and unprivileged “pointer arithmetic goes out of range” diagnostics.
