# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_bounds_deduction_non_const.c

Source group: `group-004598-3db81ea40a04`
Grouped report: `Docs/researches/groups/group-004598-3db81ea40a04_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_bounds_deduction_non_const.c`
Purpose: focused verifier tests for bounds deduction from comparisons involving non-constant scalars, across both 64-bit and 32-bit jump forms and signed/unsigned variants. Important symbols: thirty naked programs `deducing_bounds_from_non_const_*`, all driven by `bpf_ktime_get_ns()`. Dependencies/integration: verifier-only, no maps. Risks/study: useful matrix for understanding how relational ops refine ranges when one operand is another scalar register rather than an immediate.
