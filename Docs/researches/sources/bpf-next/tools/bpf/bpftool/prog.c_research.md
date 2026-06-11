# Research: sources/bpf-next/tools/bpf/bpftool/prog.c

Source group: `group-004417-432078b6e5b9`
Grouped report: `Docs/researches/groups/group-004417-432078b6e5b9_research.md`

## `sources/bpf-next/tools/bpf/bpftool/prog.c`
- Purpose: main `bpftool prog` command implementation. It covers listing/showing programs, dumping xlated/JITed instructions, pin/load/loadall, attach/detach, test-run, tracelog streaming, optional loader execution, and profiling.
- Important symbols: `parse_attach_type()`, `prep_prog_info()`, `show_prog_metadata()`, `prog_dump()`, `do_run()`, `load_with_options()`, `try_loader()`, `do_profile()`. Globals like `prog_table`, `refs_table`, `json_output`, `show_pinned`, `use_loader`, `verifier_logs`, `sign_progs` drive behavior.
- Dependencies/integration: heavily tied to libbpf/libbpf internals, kernel BPF syscalls, BTF dumping, `xlated_dumper.*`, pinned-object/reference tables from `main.h`, and generated skeleton `profiler.skel.h`. It is effectively the CLI orchestration layer over multiple bpftool subsystems.
- Risks/study notes: lots of kernel-version-sensitive branches (`ENODEV`, attach types, BTF availability, loader support). Memory/layout handling is subtle in `prep_prog_info()` and metadata parsing; instruction dump paths depend on kernel symbol visibility and `kernel.kptr_restrict`. Profile mode mixes BPF skeleton attach with perf-event setup and signal-driven cleanup, so resource-leak/error-path review is worthwhile.
