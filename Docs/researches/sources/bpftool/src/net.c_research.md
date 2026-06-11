# Research: sources/bpftool/src/net.c

Source group: `group-004686-f86e637e0e7d`
Grouped report: `Docs/researches/groups/group-004686-f86e637e0e7d_research.md`

## `sources/bpftool/src/net.c`
- Purpose: Implements `bpftool net` for showing network BPF attachments and attaching/detaching XDP/TCX programs.
- Important symbols/configuration: `enum net_attach_type`, `attach_type_strings[]`, `parse_attach_type()`, `netlink_open()/recv()`, `do_attach()`, `do_detach()`, `do_show()`, and netfilter sorting via `netfilter_link_compar()`.
- Dependencies/integration: Mixes libbpf attachment/query APIs with raw rtnetlink enumeration and the formatting helpers in `netlink_dumper.*`; uses `do_xdp_dump()` and `do_filter_dump()` for concrete output.
- Risks and study notes: Netlink parsing is manual and sequence/pid-checked; attach semantics differ by mode (`overwrite` only for XDP, `prepend` only for TCX); `do_detach()` passes `NULL` as the overwrite bool to an integer parameter, relying on `0`.
