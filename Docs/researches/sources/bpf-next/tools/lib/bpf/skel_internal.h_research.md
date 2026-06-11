# Research: sources/bpf-next/tools/lib/bpf/skel_internal.h

Source group: `group-004428-638999740912`
Grouped report: `Docs/researches/groups/group-004428-638999740912_research.md`

## `sources/bpf-next/tools/lib/bpf/skel_internal.h`
- Purpose: support header for generated loader skeletons (`*.lskel.h`) in both kernel and user-space contexts.
- Important symbols: `bpf_map_desc`, `bpf_prog_desc`, `bpf_loader_ctx`, `bpf_load_and_run_opts`, `skel_sys_bpf()`, map helpers, and `bpf_load_and_run()`.
- Dependencies: direct `bpf()` syscall or `kern_sys_bpf()`, `union bpf_attr` layout, map/prog loader behavior, and conditional kernel vs user-space allocation/mmap logic.
- Integration role: provides low-level primitives that generated skeleton loaders use to create maps, seed initial data, load a syscall-type loader program, run it with `BPF_PROG_RUN`, and remap finalized map-backed data sections.
- Risks/study notes: file comments explicitly warn ABI/layout instability across libbpf versions; `skel_finalize_map_data()` differs sharply between kernel and user space; attr sizing relies on `offsetofend()` and must track kernel UAPI growth carefully.
