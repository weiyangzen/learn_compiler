# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_direct_packet_access.c

Source group: `group-004599-31e46c38ca6f`
Grouped report: `Docs/researches/groups/group-004599-31e46c38ca6f_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_direct_packet_access.c`
- Purpose: large matrix for verifier packet-range tracking on direct packet access in tc/socket/cgroup_skb contexts.
- Important symbols/config: covers basic bounds checks, writes, comparison direction (`>`, `>=`, `<`, `<=`), double tests, arithmetic on packet/data_end pointers, xadd/spill interactions, branch pruning, subprog propagation, non-linear packet linear-size annotations, and clearing of `AT_PKT_END` after arithmetic.
- Dependencies/integration: uses `__linear_size`, `ETH_HLEN`, helper `bpf_skb_pull_data`, and many `offsetof(__sk_buff, ...)` fields; includes one subprog `reg_pkt_end_in_subprog__1`.
- Risks/study notes: this file is a primary reference for packet-pointer abstract state. Especially notable are the later tests asserting that packet-end-range marks must be invalidated after known-scalar add/sub, preventing stale safety facts.
