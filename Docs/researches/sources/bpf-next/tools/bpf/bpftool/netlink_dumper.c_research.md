# Research: sources/bpf-next/tools/bpf/bpftool/netlink_dumper.c

Source group: `group-004416-f0bda6c0f992`
Grouped report: `Docs/researches/groups/group-004416-f0bda6c0f992_research.md`

## `sources/bpf-next/tools/bpf/bpftool/netlink_dumper.c`
- Purpose: decodes rtnetlink attributes for XDP and TC BPF attachments and emits them through shared `NET_*` macros.
- Important symbols: `do_xdp_dump_one()`, `do_xdp_dump()`, `do_bpf_filter_dump()`, `do_bpf_act_dump()`, `do_filter_dump()`, and helper `xdp_dump_prog_id()`.
- Dependencies: libbpf nlattr helpers, rtnetlink/tc action headers, `netlink_dumper.h`, and globals from `main.h`.
- Integration role: formatting/decoding layer used by `net.c` after netlink message collection.
- Risks: assumes attribute trees conform to expected kernel layout; only handles BPF-specific TC actions/filters and ignores other action kinds; heavy macro-based emission obscures control flow.
- Study notes: this file is intentionally narrow: parse nested nlattrs, extract IDs/names, and emit JSON/plain in one pass.
