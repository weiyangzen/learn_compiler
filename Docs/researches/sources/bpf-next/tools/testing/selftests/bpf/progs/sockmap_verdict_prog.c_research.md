# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/sockmap_verdict_prog.c

Source group: `group-004594-3c28e4e9a933`
Grouped report: `Docs/researches/groups/group-004594-3c28e4e9a933_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/sockmap_verdict_prog.c`
Purpose: `sk_skb2` redirect verdict program selecting RX or TX sockmap based on packet bytes. It reads two control bytes, rewrites the first 8 bytes to a marker pattern, sinks local/remote ports for access coverage, and calls `bpf_sk_redirect_map()` into `sock_map_rx` or `sock_map_tx`. Study note: `sock_map_msg` and `sock_map_break` are defined for the broader test object even though unused in this function.
