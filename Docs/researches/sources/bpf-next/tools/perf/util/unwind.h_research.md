# Research: sources/bpf-next/tools/perf/util/unwind.h

Source group: `group-004563-d0a530b76582`
Grouped report: `Docs/researches/groups/group-004563-d0a530b76582_research.md`

## `sources/bpf-next/tools/perf/util/unwind.h`
Public unwind abstraction used by callchain code. It defines `unwind_entry`, callback types, the libunwind ops vtable, and build-gated inline stubs when DWARF/unwind support is absent. Integration role is the stable API boundary hiding whether perf was built with libunwind/libdw support. Study note: `best_effort` is part of the contract only for `unwind__get_entries`, not the lower setup functions.
