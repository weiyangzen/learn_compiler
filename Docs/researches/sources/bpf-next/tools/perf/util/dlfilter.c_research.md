# Research: sources/bpf-next/tools/perf/util/dlfilter.c

Source group: `group-004550-754b3e0f2853`
Grouped report: `Docs/researches/groups/group-004550-754b3e0f2853_research.md`

## `sources/bpf-next/tools/perf/util/dlfilter.c`
- Purpose: runtime host for `perf script --dlfilter` plugins, exposing sample/address-resolution helpers to a loaded shared object.
- Key pieces: `perf_dlfilter_fns` exports callbacks like `resolve_ip`, `resolve_addr`, `resolve_address`, `insn`, `srcline`, `attr`, and `object_code`; `dlfilter__open()` loads plugin entry points; `dlfilter__do_filter_event()` marshals `perf_sample` into `perf_dlfilter_sample`.
- Dependencies/integration: depends on `dlopen`/`dlsym`, perf event/sample/address-resolution code, and the ABI in `../include/perf/perf_dlfilter.h`.
- Risks/study notes: backward compatibility is handled by the `size` field and optional `priv` cleanup path; `find_dlfilter()` prefers a local readable basename (`./file`) before exec-path lookup, which is convenient but broadens loading scope; `ctx_valid` gates helper access so plugins cannot safely call back outside active filter hooks.
