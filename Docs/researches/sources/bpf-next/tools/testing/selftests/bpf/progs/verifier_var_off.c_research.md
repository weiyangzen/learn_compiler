# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_var_off.c

Source group: `group-004602-c6323a0418c9`
Grouped report: `Docs/researches/groups/group-004602-c6323a0418c9_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_var_off.c`
- Purpose: variable-offset access tests for context, stack reads/writes, indirect helper accesses, bounds checking, initialization tracking, and privileged vs unprivileged policy.
- Key symbols: `map_hash_8b`; programs like `stack_write_priv_vs_unpriv`, `stack_write_clobbers_spilled_regs`, `variable_offset_stack_access_unbounded`, `zero_sized_access_max_out_of_bound`.
- Dependencies/integration: uses multiple prog types (`lwt_in`, `cgroup/skb`, `sockops`, `socket`) and helpers like `bpf_map_lookup_elem`, `bpf_getsockopt`, `bpf_probe_read_kernel`.
- Risks/study notes: locks in tricky stack-range rules, especially max-depth accounting and how variable writes clobber spilled pointer metadata; important when changing stack state lattice.
