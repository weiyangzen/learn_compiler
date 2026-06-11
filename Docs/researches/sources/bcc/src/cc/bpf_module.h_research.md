# Research: sources/bcc/src/cc/bpf_module.h

Source group: `group-000072-200bd83a6944`
Grouped report: `Docs/researches/groups/group-000072-200bd83a6944_research.md`

## `sources/bcc/src/cc/bpf_module.h`
- Purpose: public C++ interface for `ebpf::BPFModule`, including debug flags, section representation, table accessors, and program load/attach operations.
- Important symbols/configuration: `sec_map_def` maps section name to `(bytes, size, section_id)`; debug flag enum includes `DEBUG_LLVM_IR`, `DEBUG_BPF`, `DEBUG_SOURCE`, and `DEBUG_BTF`; `BPFModule` exposes function metadata, table metadata, pretty-printer/scanner hooks, and `bcc_func_load/attach/detach`.
- Dependencies/integration: forward-declares LLVM classes and BCC internals, includes `table_storage.h` and `bcc_exception.h`; serves as the boundary between higher-level BCC APIs and LLVM/libbpf implementation files.
- Risks: many APIs return raw pointers into module-owned memory (`license()`, function starts, table desc strings); lifetime and mutability are not strongly signaled; several important behaviors (`annotate`, `finalize`, RW engine) are private and split across companion `.cc` files.
- Study notes: the header shows the main object model: one module owns compiled functions, section buffers, table descriptors, optional BTF, and map metadata.
