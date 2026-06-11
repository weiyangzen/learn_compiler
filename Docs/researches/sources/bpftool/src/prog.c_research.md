# Research: sources/bpftool/src/prog.c

Source group: `group-004686-f86e637e0e7d`
Grouped report: `Docs/researches/groups/group-004686-f86e637e0e7d_research.md`

## `sources/bpftool/src/prog.c`
- Purpose: Core implementation of `bpftool prog` for show/dump/load/pin/attach/detach/run/profile/tracelog and loader-based workflows.
- Important symbols/configuration: `enum dump_mode`, `prep_prog_info()`, `prog_dump()`, `load_with_options()`, `do_run()`, `do_profile()`, `try_loader()`, `show_prog_metadata()`, and `cmds[]`.
- Dependencies/integration: Very broad integration with libbpf program/BTF/object APIs, `xlated_dumper`, loader/signing helpers, pinned/ref tables, and optional profiler skeletons.
- Risks and study notes: This file multiplexes many responsibilities; multi-pass `bpf_prog_get_info_by_fd()` sizing is critical for dumps; map replacement during load is index/name-sensitive; metadata extraction assumes a `.rodata` array map with BTF datasec layout; profile mode depends on attach-target BTF and per-CPU perf events.
