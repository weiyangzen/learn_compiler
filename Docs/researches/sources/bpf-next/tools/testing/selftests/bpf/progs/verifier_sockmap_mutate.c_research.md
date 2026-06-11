# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_sockmap_mutate.c

Source group: `group-004601-16061e99738c`
Grouped report: `Docs/researches/groups/group-004601-16061e99738c_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_sockmap_mutate.c`
Purpose: tests where sockmap/sockhash delete/update/lookup-mutate operations are permitted across program types and contexts. Important symbols: local BTF-like `sock`/`bpf_iter__sockmap` structs, `sockhash`, `sockmap`, inline helpers `test_sockmap_*`, and per-program-type entrypoints. Dependencies/integration: uses `bpf_map_delete_elem`, `bpf_map_update_elem`, `bpf_map_lookup_elem`, `bpf_sk_release`, plus dedicated `bpf_sock_map_update`/`bpf_sock_hash_update` in sockops. Risks/study notes: program-type capability is the main axis; some contexts can delete but not update, and lookup-update paths can fail solely because `bpf_sk_release` is unavailable there.
