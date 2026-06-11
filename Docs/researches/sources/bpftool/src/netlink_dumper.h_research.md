# Research: sources/bpftool/src/netlink_dumper.h

Source group: `group-004686-f86e637e0e7d`
Grouped report: `Docs/researches/groups/group-004686-f86e637e0e7d_research.md`

## `sources/bpftool/src/netlink_dumper.h`
- Purpose: Macro layer that abstracts JSON vs plain-text emission for net attachment dumping.
- Important symbols/configuration: `NET_START_OBJECT`, `NET_START_ARRAY`, `NET_DUMP_UINT`, `NET_DUMP_STR`, and related nested/final variants.
- Dependencies/integration: Relies on global `json_output` and `json_wtr`; included by `net.c` and `netlink_dumper.c`.
- Risks and study notes: These macros emit control-flow braces directly; misuse can make code structure harder to reason about and can hide output asymmetries between text and JSON.
