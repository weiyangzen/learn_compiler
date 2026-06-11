# Research: sources/bcc/src/cc/bpf_module.cc

Source group: `group-000072-200bd83a6944`
Grouped report: `Docs/researches/groups/group-000072-200bd83a6944_research.md`

## `sources/bcc/src/cc/bpf_module.cc`
- Purpose: core BPF compilation/load pipeline. It parses C/IR via Clang, optimizes LLVM IR, materializes BPF object sections, builds BTF metadata, creates maps, rewrites pseudo map FDs, and exposes loaded function/table metadata.
- Important symbols/configuration: `MyMemoryManager` captures emitted section buffers and symbol sizes during MCJIT finalization; debug flags drive IR/source/BTF dumping; `load_c()` / `load_string()` follow parse -> annotate/annotate_light -> `finalize()`; `bcc_func_load()` populates `bpf_prog_load_opts`, including BTF func/line info when available.
- Dependencies/integration: tightly coupled to LLVM MCJIT, Clang frontend (`ClangLoader`), libbpf wrappers, `BTF`, `ExportedFiles`, `TableStorage`, and `ProgFuncInfo`; `load_maps()` consumes `fake_fd_map_` emitted by the frontend and updates generated instructions in-place.
- Risks: heavy LLVM version branching increases maintenance cost; error handling is mostly `stderr` + `-1`; manual deep-copy/free logic when `rw_engine` is disabled is easy to break; map creation order for inner maps is stateful; program/tag dump logic writes to filesystem paths under `BCC_PROG_TAG_DIR`.
- Study notes: `finalize()` is the central path to trace; `load_btf()` only activates if both `.BTF` and `.BTF.ext` sections are present; `create_maps()` optionally attaches BTF type IDs to maps and handles pinned-map reopen/pin workflows.
