# Research: sources/bpf-next/tools/lib/bpf/gen_loader.c

Source group: `group-004426-c2070cc53dfd`
Grouped report: `Docs/researches/groups/group-004426-c2070cc53dfd_research.md`

## `sources/bpf-next/tools/lib/bpf/gen_loader.c`
- Purpose: generates an embedded BPF “loader program” plus associated data blob that can perform `sys_bpf` operations, create maps, load BTF/programs, apply relocations, and return resulting FDs through a loader context.
- Important symbols: `struct loader_stack` defines runtime stack layout; `struct bpf_gen` buffers instructions/data externally and is manipulated by `bpf_gen__init()`, `bpf_gen__finish()`, `bpf_gen__load_btf()`, `bpf_gen__map_create()`, `bpf_gen__prog_load()`, `bpf_gen__map_update_elem()`, `bpf_gen__populate_outer_map()`, and `bpf_gen__map_freeze()`. Low-level emitters like `emit()`, `emit_sys_bpf()`, `emit_check_err()`, and the various `move_*` helpers are the core codegen machinery.
- Dependencies/configuration: uses BPF instruction macros, `union bpf_attr` layout, skeleton/internal generator headers, SHA-256 helpers for optional signature matching, and target-endianness conversion via `tgt_endian()`. Hard caps are compiled in: `MAX_USED_MAPS`, `MAX_USED_PROGS`, `MAX_KFUNC_DESCS`.
- Integration role: this is the code-generation backend for libbpf’s generated loaders/skeletons. It serializes loader intent into a self-contained BPF program that runs in-kernel-like execution context, including extern/kfunc relocation patching and attach-target discovery.
- Risks: many invariants are size- and offset-sensitive. Failures can come from instruction/data buffer growth, 16-bit branch reachability, fd-array limits, duplicated kfunc bookkeeping, and endianness conversion of both instructions and metadata blobs. Cleanup/error handling is non-trivial because the generated program must close temporary FDs on failure paths.
- Study notes: read it as a compiler backend, not a normal loader. There are two outputs: instruction stream and data blob. Relocations are patched by emitting helper calls that discover BTF IDs, module BTF FDs, or kallsyms addresses and then rewrite previously emitted instructions in-place inside the blob.
