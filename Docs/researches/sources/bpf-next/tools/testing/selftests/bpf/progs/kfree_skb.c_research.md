# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/kfree_skb.c

Source group: `group-004593-6b059b8cebd6`
Grouped report: `Docs/researches/groups/group-004593-6b059b8cebd6_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/kfree_skb.c`
Purpose: packet/free-path tracing plus fentry/fexit verification on `eth_type_trans`. It defines local mirror structs for `sk_buff`, `net_device`, related callbacks, extracts metadata using `__builtin_preserve_access_index`, probes packet bytes, emits debug prints, optionally outputs packet data through a perf-event array, and checks that fentry/fexit see different packet lengths around L2 header consumption. Risks: the local struct layouts must match kernel ABIs closely enough for CO-RE-style access.
