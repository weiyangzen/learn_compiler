# Research: sources/bcc/src/cc/bcc_common.cc

Source group: `group-000071-c071ea93fe0d`
Grouped report: `Docs/researches/groups/group-000071-c071ea93fe0d_research.md`

## `sources/bcc/src/cc/bcc_common.cc`
C ABI shim over `ebpf::BPFModule`. It exports creation/destruction, function/table metadata accessors, key/leaf formatters/parsers, perf event field introspection, and `bcc_func_load`, turning the C++ module object into an opaque `void *` handle for other language bindings or C consumers. Dependencies are entirely on `BPFModule` and C-compatible wrappers. Integration role is ABI stabilization: public C entrypoints live here even when implementation is C++.
