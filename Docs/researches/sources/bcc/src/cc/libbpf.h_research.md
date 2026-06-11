# Research: sources/bcc/src/cc/libbpf.h

Source group: `group-000074-152b87be3ebd`
Grouped report: `Docs/researches/groups/group-000074-152b87be3ebd_research.md`

## `sources/bcc/src/cc/libbpf.h`
- Purpose: public C header for the mini-lib used by BCC consumers, exposing map/program load APIs, attach helpers, perf/ringbuf access, iterator helpers, bpffs helpers, and BPF instruction-construction macros.
- Important symbols: `bcc_create_map_attr`, `bcc_perf_buffer_opts`, `bcc_prog_load[_xattr]()`, attach/detach APIs, ringbuf APIs, `LOG_BUF_SIZE`, `BPF_FN_PREFIX`, and instruction macros like `BPF_LD_IMM64`, `BPF_LD_MAP_FD`, `BPF_JMP_IMM`.
- Dependencies/config: includes Linux `bpf.h`, C types, and forward-declares `struct bpf_prog_load_opts`; API shape assumes libbpf-compatible types and kernel enum values.
- Integration role: ABI surface for C/C++ callers and FFI bindings; also documents the load/logging contract used by higher layers.
- Risks/study notes: header exposes raw pointers and mutable buffers, so callers must manage lifetimes carefully. Instruction macros are ABI-relevant and worth studying alongside kernel verifier expectations.
