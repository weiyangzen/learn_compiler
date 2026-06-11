# Research: sources/bpf-next/include/net/seg6_local.h

Source group: `group-003839-8d41b4e9994c`
Grouped report: `Docs/researches/groups/group-003839-8d41b4e9994c_research.md`

## `sources/bpf-next/include/net/seg6_local.h`
- Purpose: local SRv6 helper declarations, especially for BPF access to SRH state.
- Important symbols: `seg6_lookup_nexthop()`, `seg6_bpf_has_valid_srh()`, `struct seg6_bpf_srh_state`, and `DECLARE_PER_CPU(seg6_bpf_srh_states)`.
- Dependencies/integration: depends on per-CPU storage, IPv6 SRH structs, and local locking (`local_lock_t`); intended for seg6 local actions and eBPF integration.
- Risks: per-CPU cached SRH state with lock protection indicates nontrivial reentrancy/softirq constraints; misuse could leak stale SRH pointers across packet handling.
- Study notes: this is a narrow internal header; the per-CPU state object is the key design clue.
