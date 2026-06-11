# Research: sources/bpf-next/kernel/bpf/states.c

Source group: `group-003905-bca6179c9bcd`
Grouped report: `Docs/researches/groups/group-003905-bca6179c9bcd_research.md`

## `sources/bpf-next/kernel/bpf/states.c`

This file implements verifier state pruning, equivalence checking, SCC-aware backedge handling, and related memory-management heuristics. It is central to verifier complexity control: `bpf_is_state_visited()` decides whether the current state can be pruned, whether an infinite loop is detected, and when a new checkpointed state should be stored.

Important subsystems are:
- State lifetime/accounting: `update_peak_states()`, `state_parent_as_list()`, `maybe_free_verifier_state()`, `bpf_update_branch_counts()`.
- SCC/backedge tracking: `compute_scc_callchain()`, `scc_visit_lookup()`, `scc_visit_alloc()`, `maybe_enter_scc()`, `maybe_exit_scc()`, `add_scc_backedge()`, `propagate_backedges()`, `incomplete_read_marks()`.
- State normalization and comparison: `clean_verifier_state()`, `__clean_func_state()`, `regsafe()`, `stacksafe()`, `stack_arg_safe()`, `refsafe()`, `states_equal()`, plus ID-mapping helpers `check_ids()` and `check_scalar_ids()`.

`regsafe()` is the core semantic comparator: it enforces exact type equality, handles scalar range/tnum subset reasoning, preserves ID/ref-object relationships via `bpf_idmap`, and has special cases for packet pointers, stack pointers, arena pointers, dynptr/iterator/IRQ stack slots, and exact-vs-range comparisons. `stacksafe()` mirrors that logic for spilled register state and stack slot typing, including handling of half-slot liveness and pseudo-unbound scalars via `unbound_reg`. `states_equal()` composes register, stack, stack-arg, ref-state, frame, speculative, and callsite checks.

Integration role is deep inside verifier control flow. `bpf_is_state_visited()` traverses explored states at an instruction index, applies special logic for iterators (`is_iter_next_insn`, `iter_active_depths_differ`), `may_goto`, callbacks, SCC-incomplete states, and pruning heuristics (`miss_cnt`, `hit_cnt`, free-list eviction). It also creates preserved verifier-state snapshots for later reuse.

Main risks are correctness bugs in equivalence rules and convergence logic. A false-positive equality can unsafely prune verification; a false-negative increases verifier cost. The SCC machinery exists specifically because liveness/precision marks are incomplete inside loops, so pruning behavior depends on careful delayed propagation. Study notes: read `bpf_is_state_visited()` alongside the helper comparators; the file’s main value is how those pieces are orchestrated, not any single comparator in isolation.
