# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/net_timestamping.c

Source group: `group-004594-3c28e4e9a933`
Grouped report: `Docs/researches/groups/group-004594-3c28e4e9a933_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/net_timestamping.c`
Purpose: test timestamping sockops callbacks, forbidden helper access in those callbacks, and latency accounting across sendmsg/sched/send-sw/ack stages. Important symbols are storage map `sk_stg_map`, hash `time_map`, counters like `nr_snd`/`nr_ack`, `delay_info`, and `bpf_test_delay()` which correlates socket cookie plus `tskey`. Dependencies include `bpf_sock_ops_enable_tx_tstamp` ksym, kernel `skb_shared_info` layout, and sockops callback opcodes; risk is manual pointer arithmetic on `skb->head + skb->end` and global counters make this very test-specific.
