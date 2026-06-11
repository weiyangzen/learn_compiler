# Research: sources/bpftool/src/netlink_dumper.c

Source group: `group-004686-f86e637e0e7d`
Grouped report: `Docs/researches/groups/group-004686-f86e637e0e7d_research.md`

## `sources/bpftool/src/netlink_dumper.c`
- Purpose: Shared formatting/parsing helpers for XDP and tc-bpf netlink payloads.
- Important symbols/configuration: `do_xdp_dump_one()`, `do_bpf_dump_one_act()`, `do_bpf_filter_dump()`, `do_filter_dump()`, plus `xdp_dump_prog_id()` for uniform mode/id emission.
- Dependencies/integration: Depends on libbpf netlink attribute helpers and output macros from `netlink_dumper.h`; called from `net.c`.
- Risks and study notes: Only `kind == "bpf"` tc filters/actions are surfaced; JSON/plain branching is largely macro-driven, so formatting changes should be checked in both modes.
