# Research: sources/bpf-next/tools/perf/util/unwind-libunwind-local.c

Source group: `group-004563-d0a530b76582`
Grouped report: `Docs/researches/groups/group-004563-d0a530b76582_research.md`

## `sources/bpf-next/tools/perf/util/unwind-libunwind-local.c`
Alternative DWARF unwinder built on local libunwind APIs, including custom remote-address-space callbacks over perf samples, ELF `.eh_frame_hdr` / `.debug_frame` parsing, and per-arch register access. Important pieces are encoded-value readers, unwind-spec discovery, `find_proc_info`, memory/register accessors, `_unwind__prepare_access`, and `_unwind__get_entries`. Dependencies include libunwind internals, ELF parsing, perf register mapping, maps/DSOs, and optional arch-specific helpers. Risk is highest here: this code reimplements enough unwind metadata discovery to be subtle, architecture-sensitive, and easy to break on unusual binaries or partial symbol sources.
