# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_bpf_get_stack.c

Source group: `group-004599-31e46c38ca6f`
Grouped report: `Docs/researches/groups/group-004599-31e46c38ca6f_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_bpf_get_stack.c`
- Purpose: validates range refinement on return value `R0` from `bpf_get_stack()` and `bpf_get_task_stack()`.
- Important symbols/config: `struct test_val`; `map_array_48b` and `map_hash_48b`; `stack_return_r0_within_range()` checks helper return bounds against buffer extents, while `return_r0_range_is_refined()` ensures positive `bpf_get_task_stack()` result becomes valid length for `bpf_seq_write()`.
- Dependencies/integration: uses `bpf_map_lookup_elem`, `bpf_get_stack`, `bpf_get_task_stack`, `bpf_seq_write`; `SEC("tracepoint")` and `SEC("iter/task")` cover two verifier contexts.
- Risks/study notes: this file is about post-helper scalar range tracking, not stack walking correctness. Watch how sign-extension of `r0`, NULL checks, and buffer provenance from map lookups are used to force verifier precision.
