# Research: sources/bpf-next/tools/lib/bpf/libbpf.h

Source group: `group-004427-1fb88b2982ce`
Grouped report: `Docs/researches/groups/group-004427-1fb88b2982ce_research.md`

## `sources/bpf-next/tools/lib/bpf/libbpf.h`
- Purpose: primary public libbpf API header for opening, preparing, loading, attaching, pinning, querying, and linking eBPF objects, programs, maps, links, ring/perf buffers, and skeletons.
- Important symbols/configuration: `libbpf_major_version()`, `libbpf_minor_version()`, `libbpf_version_string()`, `enum libbpf_errno`, `libbpf_set_print()`, `struct bpf_object_open_opts`, many `*_opts` structs with `sz` plus `type__last_field` compatibility markers, and broad object/program/map/link accessors and attach APIs.
- Dependencies: relies on Linux UAPI types from `<linux/bpf.h>`, common macros from `libbpf_common.h`, and legacy compatibility declarations from `libbpf_legacy.h`.
- Integration role: defines the stable surface that the rest of this directory implements; many internal helpers in other files are there to satisfy these declarations and preserve ABI/behavior.
- Risks: this API is heavily stateful. Many setters only work before object load; instruction streams can change between open/prepare/load; options structs require correct `.sz`; some APIs are explicitly thread-safe (`libbpf_set_print()`), while global registration APIs elsewhere are not.
- Study notes: the file shows libbpf’s compatibility pattern clearly: opaque structs, forward/backward-compatible options structs, “auto” behaviors (`autoload`, `autoattach`, implicit token creation), and public APIs grouped around object lifecycle, attachment families, runtime buffers, probing, skeletons, generated loaders, and static linking.
