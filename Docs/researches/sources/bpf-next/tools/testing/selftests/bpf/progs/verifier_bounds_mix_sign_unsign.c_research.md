# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_bounds_mix_sign_unsign.c

Source group: `group-004598-3db81ea40a04`
Grouped report: `Docs/researches/groups/group-004598-3db81ea40a04_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_bounds_mix_sign_unsign.c`
Purpose: negative/positive verifier tests for combining signed and unsigned bounds when using scalars as map offsets or helper size arguments. Important symbols: `map_hash_8b` and fifteen naked programs `signed_and_unsigned_variant_*`. Dependencies/integration: uses `bpf_ktime_get_ns()`, `bpf_map_lookup_elem()`, and in one case `bpf_skb_load_bytes()`. Risks/study: recurring failure is “unbounded min value”; the interesting part is how mixed signed/unsigned comparisons fail to sufficiently constrain negative offsets.
