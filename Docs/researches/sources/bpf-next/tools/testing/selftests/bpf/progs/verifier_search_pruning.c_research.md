# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_search_pruning.c

Source group: `group-004601-16061e99738c`
Grouped report: `Docs/researches/groups/group-004601-16061e99738c_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_search_pruning.c`
Purpose: verifier pruning/state-equivalence regression tests covering pointer/scalar confusion, liveness, varlen map access, branch coverage, stack initialization, spill precision, and loop checkpointing. Important symbols: `map_hash_48b`, `map_hash_8b`, cases like `state_equality_check_way_*`, `tracking_for_u32_spill_fill`, `and_register_parent_chain_bug`, and `short_loop1`. Dependencies/integration: uses classic helpers plus `BPF_F_TEST_STATE_FREQ` and expected verifier logs/errors to validate search pruning behavior. Risks/study notes: these tests are fragile by design because they target verifier pruning bugs where a wrong merge can silently hide an invalid path or make verification explode.
