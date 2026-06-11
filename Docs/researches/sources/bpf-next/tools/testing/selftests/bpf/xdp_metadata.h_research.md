# Research: sources/bpf-next/tools/testing/selftests/bpf/xdp_metadata.h

Source group: `group-004606-337fe5ce5f47`
Grouped report: `Docs/researches/groups/group-004606-337fe5ce5f47_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/xdp_metadata.h`
Purpose: compact ABI for metadata exchanged around XDP hardware-metadata tests. Important symbols are protocol EtherType fallbacks, `BIT`, `enum xdp_meta_field`, and `struct xdp_meta` holding timestamp/hash/VLAN metadata or error codes. Integration role: shared memory layout between BPF-side metadata producer and user-space verifier. Risks/study notes: packed semantics depend on unions and field ordering; both sides must agree on `hint_valid` and per-field error interpretation.
