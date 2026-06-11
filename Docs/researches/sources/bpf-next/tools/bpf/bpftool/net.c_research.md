# Research: sources/bpf-next/tools/bpf/bpftool/net.c

Source group: `group-004416-f0bda6c0f992`
Grouped report: `Docs/researches/groups/group-004416-f0bda6c0f992_research.md`

## `sources/bpf-next/tools/bpf/bpftool/net.c`
- Purpose: implements `bpftool net` commands for showing network BPF attachments and attaching/detaching XDP or TCX programs.
- Important symbols: netlink plumbing (`netlink_open`, `netlink_recv`, `netlink_get_*`), attachment helpers (`parse_attach_type`, `do_attach_detach_xdp`, `do_attach_tcx`, `do_detach_tcx`), display flows (`do_show`, `show_dev_tc_bpf*`, `show_link_netfilter`), and `query_flow_dissector()`.
- Dependencies: rtnetlink, libbpf program query/attach APIs, XDP and TC constants, `netlink_dumper.h`, and `main.h`.
- Integration role: aggregates multiple network attachment sources: XDP via netlink, TC/clsact via rtnetlink, TCX/netkit via `bpf_prog_query_opts`, flow dissector via `bpf_prog_query`, and netfilter via `bpf_link` enumeration.
- Risks: significant kernel-feature variability; several paths silently degrade on old kernels; `do_detach()` passes `NULL` into a `bool overwrite` parameter for XDP detach, which works as false but is stylistically odd; output assembly mixes direct netlink inspection with later BPF queries.
- Study notes: `do_show()` is orchestrator-heavy; read it together with `netlink_dumper.c` to follow how raw nlattrs become user-visible records.
