# Research: sources/bpf-next/tools/bpf/bpftool/netlink_dumper.h

Source group: `group-004416-f0bda6c0f992`
Grouped report: `Docs/researches/groups/group-004416-f0bda6c0f992_research.md`

## `sources/bpf-next/tools/bpf/bpftool/netlink_dumper.h`
- Purpose: defines output macros that abstract JSON vs plain-text emission for net/XDP/TC dumping code.
- Important symbols: `NET_START_OBJECT`, `NET_END_OBJECT*`, `NET_START_ARRAY`, `NET_END_ARRAY`, `NET_DUMP_UINT`, `NET_DUMP_STR`, and related helpers.
- Dependencies: relies on global `json_output` and `json_wtr` from `main.h`.
- Integration role: keeps `net.c` and `netlink_dumper.c` concise by centralizing dual-format rendering patterns.
- Risks: macro-based control flow can hide braces and make debugging harder; macros directly write to `stdout`/`json_wtr`, so they are not reusable outside bpftool’s global-output model.
- Study notes: understanding these macros makes the net-related files much easier to read.
