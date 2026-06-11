# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_cgroup_storage.c

Source group: `group-004599-31e46c38ca6f`
Grouped report: `Docs/researches/groups/group-004599-31e46c38ca6f_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_cgroup_storage.c`
- Purpose: checks correct and incorrect use of `bpf_get_local_storage()` with cgroup storage and percpu cgroup storage maps.
- Important symbols/config: maps `cgroup_storage`, `percpu_cgroup_storage`, and control map `map_hash_8b`; each family has one success case plus failures for wrong map type, bogus FD load, out-of-bounds access, negative offset, and non-zero flags.
- Dependencies/integration: uses raw `BPF_RAW_INSN` pseudo-map-FD load for invalid-FD coverage; attached to `cgroup/skb`.
- Risks/study notes: tests helper argument typing and returned map-value bounds together. Unprivileged message differences around leaking address-valued `R2` are also part of the contract.
