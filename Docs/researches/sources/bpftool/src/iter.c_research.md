# Research: sources/bpftool/src/iter.c

Source group: `group-004685-4db316d046a3`
Grouped report: `Docs/researches/groups/group-004685-4db316d046a3_research.md`

## `sources/bpftool/src/iter.c`
- Purpose: implements `bpftool iter pin`, loading an iterator object, attaching its first program as an iterator link, and pinning that link into bpffs.
- Important symbols/config: `do_pin()` accepts `OBJ PATH [map MAP]`; optional `map` populates `bpf_iter_attach_opts.link_info` for map-targeted iterators; it always uses the first program returned by `bpf_object__next_program(obj, NULL)`.
- Dependencies/integration: reuses `map_parse_fd()` and `mount_bpffs_for_file()` from the shared utility layer and relies on libbpf object lifecycle plus `bpf_program__attach_iter()`/`bpf_link__pin()`.
- Risks/study notes: there is no validation that the object has exactly one iterator program or that the first program is the intended one; only `map`-specific link info is supported here, so other iterator target parameterizations visible elsewhere in bpftool are not surfaced by this command.
