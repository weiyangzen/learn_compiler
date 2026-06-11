# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/netns_cookie_prog.c

Source group: `group-004594-3c28e4e9a933`
Grouped report: `Docs/researches/groups/group-004594-3c28e4e9a933_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/netns_cookie_prog.c`
Purpose: validate `bpf_get_netns_cookie()` across sockops, sk_msg, tcx ingress, and cgroup skb ingress. It stores per-socket cookies in `sockops_netns_cookies`/`sk_msg_netns_cookies`, moves a socket into `sock_map`, and records both `NULL` and packet-context cookie results into globals. Study note: the file checks API availability and context-dependent behavior rather than enforcing namespace policy.
