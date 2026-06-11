# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_scalar_ids.c

Source group: `group-004601-16061e99738c`
Grouped report: `Docs/researches/groups/group-004601-16061e99738c_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_scalar_ids.c`
Purpose: deep verifier-state tests for scalar ID linking, precision backtracking, cached-state equivalence, and subregister definition preservation. Important symbols: many `__msg` expectations, `BPF_F_TEST_STATE_FREQ`, nested subprogs (`precision_many_frames__*`, `precision_stack__foo`), and cases like `check_ids_in_regsafe` and `linked_regs_and_subreg_def`. Dependencies/integration: tied tightly to verifier internals such as linked scalar IDs, `mark_precise`, `regsafe`, and cached-state pruning; not runtime-functional code. Risks/study notes: the exact log expectations are the contract; study this file as a map of verifier precision propagation rules across branches, frames, stack slots, and zero-extension handling.
