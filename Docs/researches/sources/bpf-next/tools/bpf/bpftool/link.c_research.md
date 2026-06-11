# Research: sources/bpf-next/tools/bpf/bpftool/link.c

Source group: `group-004416-f0bda6c0f992`
Grouped report: `Docs/researches/groups/group-004416-f0bda6c0f992_research.md`

## `sources/bpf-next/tools/bpf/bpftool/link.c`
- Purpose: implements `bpftool link` commands for showing/listing links, pinning them, and detaching them.
- Important symbols: `link_parse_fd()`, `do_show()`, `do_show_link()`, `show_link_close_json/plain()`, many per-link-type render helpers (`show_iter_*`, `show_kprobe_multi_*`, `show_perf_event_*`, `netfilter_dump_*`), and `do_detach()`.
- Dependencies: libbpf link/prog APIs, perf event constants, `hashmap` for pinned-path and PID-reference lookup, `json_writer`, `xlated_dumper.h` symbol helpers, and shared object-ref support from `pids.c`.
- Integration role: primary introspection surface for kernel `bpf_link` objects, enriching raw link info with pinned paths, owning PIDs, program type details, symbol names, and device names.
- Risks: `do_show_link()` uses a retry/reallocate pattern for variable-length kernel info fields and must keep the shape in sync with kernel `bpf_link_info`; `show_kprobe_multi_*()` relies on symbol ordering and CET/IBT heuristics; some helpers write through global `json_wtr` instead of the passed writer parameter.
- Study notes: link rendering is split cleanly by `info->type`; the global `link_table`/`refs_table` enrichment path is shared with `map.c`.
