# Research: sources/bpf-next/tools/perf/util/dsos.c

Source group: `group-004550-754b3e0f2853`
Grouped report: `Docs/researches/groups/group-004550-754b3e0f2853_research.md`

## `sources/bpf-next/tools/perf/util/dsos.c`
- Purpose: manages collections of DSOs as a dynamically-sized, mostly-sorted array optimized for fast iteration plus name/id lookup.
- Key pieces: `dsos__init/exit`, `__dsos__add`, `__dsos__find_by_longname_id`, `dsos__findnew_id`, `dsos__read_build_ids`, `dsos__findnew_module_dso`, and `dsos__find_kernel_dso`.
- Dependencies/integration: built directly on `struct dso`, namespace/build-id helpers, and used by machine/session ownership code.
- Risks/study notes: long-name lookups use sort + `bsearch`, but short-name lookups are linear scans; improving a DSO id can invalidate sort order, so code explicitly marks arrays unsorted; read-lock paths may upgrade to write-lock internally to restore sorting.
