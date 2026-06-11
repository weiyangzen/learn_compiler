# Research: sources/bpf-next/tools/perf/util/unwind-libdw.c

Source group: `group-004563-d0a530b76582`
Grouped report: `Docs/researches/groups/group-004563-d0a530b76582_research.md`

## `sources/bpf-next/tools/perf/util/unwind-libdw.c`
Implements DWARF-based user stack unwinding on top of elfutils `libdwfl`, using perf’s sampled register set and user stack dump plus mapped DSOs as memory sources. Important flow: module reporting (`__report_module`), memory/register callbacks, `dwfl_thread_state_registers`, frame walking in `frame_callback`, and exported `unwind__get_entries`. Dependencies are extensive: libdw/libdwfl, DSO/map/thread lookup, perf register architecture mapping, and cached per-address-space `Dwfl` storage in `maps`. Risks are high: unwind accuracy depends on correct `e_machine`/register translation, module reporting, and mixed stack-vs-DSO memory reads; failure handling is intentionally best-effort in some modes.
