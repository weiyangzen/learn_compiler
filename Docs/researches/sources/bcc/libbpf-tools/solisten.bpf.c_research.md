# Research: sources/bcc/libbpf-tools/solisten.bpf.c

Source group: `group-000070-bd46a8a7a2a5`
Grouped report: `Docs/researches/groups/group-000070-bd46a8a7a2a5_research.md`

## `sources/bcc/libbpf-tools/solisten.bpf.c`
eBPF tracer for `inet_listen`, with both kprobe/kretprobe and `fexit` implementations. `fill_event()` extracts socket family/type, port, local address, and task name; kprobe mode stages data in `values` by TID, while `fexit` emits in one shot to `events`. Risks are mostly protocol assumptions: `handle_event` on the user side treats non-`AF_INET` as IPv6, and the BPF side does not reject other families inside `fill_event()`.
