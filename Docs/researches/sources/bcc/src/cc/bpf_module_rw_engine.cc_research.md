# Research: sources/bcc/src/cc/bpf_module_rw_engine.cc

Source group: `group-000072-200bd83a6944`
Grouped report: `Docs/researches/groups/group-000072-200bd83a6944_research.md`

## `sources/bcc/src/cc/bpf_module_rw_engine.cc`
- Purpose: host-side LLVM JIT that synthesizes `sscanf`/`snprintf` helpers for table key/value pretty-printing and parsing based on LLVM types.
- Important symbols/configuration: `bpf_module_rw_engine_enabled()` returns true here; `parse_type()` recursively turns LLVM structs/arrays/integers/pointers into format strings and argument lists; `make_reader()` and `make_writer()` emit runtime helper functions; `annotate()` binds them into `TableDesc` callbacks.
- Dependencies/integration: uses native LLVM target init, MCJIT, `IRBuilder`, and the `BPFModule` table-storage traversal; paired with `bpf_module.cc` through `annotate()` and `finalize_rw()`.
- Risks: unions and richer type constructs are unsupported; string-array parsing is complex and split across multiple `sscanf` calls because empty strings are a special case; many LLVM-version compatibility branches exist for opaque pointers and API churn.
- Study notes: this file is not about BPF bytecode generation; it generates host-machine helper code so BCC can render and parse map keys/values using the same inferred LLVM types.
