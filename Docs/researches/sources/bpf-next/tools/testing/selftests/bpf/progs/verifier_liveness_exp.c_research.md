# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_liveness_exp.c

Source group: `group-004600-03f7ba09ea27`
Grouped report: `Docs/researches/groups/group-004600-03f7ba09ea27_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_liveness_exp.c`
Synthetic complexity bomb for `analyze_subprog()` liveness analysis. The `C()` and `CALLS_50()` macros generate a 50-way branching call tree across `exp_sub1`..`exp_sub7`, with unique FP-derived offsets at each site so memoization by argument shape is defeated. Integration role is purely algorithmic guardrail testing; the expected failure message proves the verifier enforces a complexity limit instead of soft-locking or exploding memory.
