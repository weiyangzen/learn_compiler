# Research: sources/bpf-next/tools/bpf/bpftool/iter.c

Source group: `group-004416-f0bda6c0f992`
Grouped report: `Docs/researches/groups/group-004416-f0bda6c0f992_research.md`

## `sources/bpf-next/tools/bpf/bpftool/iter.c`
- Purpose: implements `bpftool iter pin`, which loads a BPF iterator program, optionally binds iterator link info to a map target, attaches it, and pins the resulting link in bpffs.
- Important symbols: `do_pin()`, `do_help()`, `do_iter()`.
- Dependencies: libbpf object/program/link APIs, `bpf_iter_attach_opts`, shared helpers from `main.h` such as `map_parse_fd()`, `mount_bpffs_for_file()`, `cmd_select()`, and CLI argument macros.
- Integration role: thin command wrapper for iterator attachment, complementary to `link.c` pin/show flows.
- Risks: assumes the first program in the object is the iterator program (`bpf_object__next_program(obj, NULL)`); only parses the optional `map` attachment context; cleanup is manual but straightforward.
- Study notes: good example of bpftool’s common pattern: parse arguments, open/load object, attach first matching program, pin link, destroy transient handles.
