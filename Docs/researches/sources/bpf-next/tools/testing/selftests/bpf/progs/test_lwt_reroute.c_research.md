# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_lwt_reroute.c

Source group: `group-004596-53895209969d`
Grouped report: `Docs/researches/groups/group-004596-53895209969d_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_lwt_reroute.c`
Small LWT xmit reroute test that sets `skb->mark` from the IPv4 destination’s low byte and returns `BPF_LWT_REROUTE` when nonzero. It reads packet data directly from the skb and avoids re-marking packets that already have a mark. This file isolates the reroute decision path with minimal helpers.
