# Research: sources/bpf-next/tools/lib/bpf/bpf_gen_internal.h

Source group: `group-004424-da2203cce8d5`
Grouped report: `Docs/researches/groups/group-004424-da2203cce8d5_research.md`

## `sources/bpf-next/tools/lib/bpf/bpf_gen_internal.h`
- Purpose: internal declarations for libbpf’s BPF skeleton/loader generation machinery, not public API.
- Important symbols/configuration: `struct ksym_relo_desc` records unresolved extern/kernel symbol relocation metadata; `struct ksym_desc` tracks resolved extern/kfunc/typeless symbol details; `struct bpf_gen` is the generator state object holding output buffers, endian mode, cleanup label, counts, logging/error state, core relocations, attach target metadata, FD array state, and SHA256 hash instruction offsets.
- Dependencies: `bpf.h` for public option structs and enums; `libbpf_internal.h` for internal types like `gen_loader_opts`, `bpf_core_relo`, `SHA256_DWORD_SIZE`.
- Integration role: function declarations such as `bpf_gen__map_create()`, `bpf_gen__prog_load()`, `bpf_gen__record_extern()`, and `bpf_gen__record_relo_core()` imply a code generator that serializes BPF loading steps and relocation metadata into some generated loader representation.
- Risks: strongly coupled to private libbpf internals and loader code not shown here; buffer pointers (`data_cur`, `insn_cur`) and manual counts suggest sensitivity to layout/accounting bugs; internal structs mix several responsibilities, so invariants likely span multiple implementation files.
- Study notes: treat this as an internal schema/header. The notable concepts are generated loader state, extern/ksym relocation tracking, and delayed map/program population metadata.
