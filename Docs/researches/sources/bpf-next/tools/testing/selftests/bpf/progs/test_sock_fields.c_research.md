# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_sock_fields.c

Source group: `group-004597-61bb9661a85a`
Grouped report: `Docs/researches/groups/group-004597-61bb9661a85a_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_sock_fields.c`
- Purpose/integration: three `cgroup_skb` programs exercise socket field access on ingress/egress, copy selected `bpf_sock`/`bpf_tcp_sock` fields into globals for user-space inspection, and log failing line numbers into `linum_map`.
- Key symbols/deps/risks: `skcpy`, `tpcpy`, `RET_LOG`, `read_sk_dst_port`, `sk_pkt_out_cnt*` SK_STORAGE maps, and globals like `srv_sa6`, `listen_sk`, `lsndtime`. Depends on `bpf_sk_fullsock`, `bpf_tcp_sock`, `bpf_skc_to_tcp_sock`, cgroup ID helpers, spin locks, and endian helpers; relies on user space preloading server address/storage and on the noted `dst_port` load-width rewrite quirk.
