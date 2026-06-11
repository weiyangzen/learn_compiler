# Research: sources/bpf-next/tools/bpf/bpftool/gen.c

Source group: `group-004416-f0bda6c0f992`
Grouped report: `Docs/researches/groups/group-004416-f0bda6c0f992_research.md`

## `sources/bpf-next/tools/bpf/bpftool/gen.c`
- Purpose: implements `bpftool gen` subcommands for BPF object linking (`object`), skeleton/subskeleton header generation, and minimized CO-RE target BTF generation (`min_core_btf`).
- Important symbols: `do_skeleton()`, `do_subskeleton()`, `do_object()`, `do_min_core_btf()`, `gen_trace()`, `codegen_*()` helpers, `gen_st_ops_shadow*()` for `struct_ops` shadow views, and the `btfgen_*()` family for relocation-driven BTF minimization.
- Key configuration/behavior: respects global flags from `main.c`/`main.h` such as `use_loader`, `sign_progs`, `verifier_logs`, `private_key_path`, and `cert_path`; loader mode emits self-loading skeletons with embedded loader bytecode and optional signatures.
- Dependencies: heavy on libbpf/BTF APIs (`bpf_object__*`, `btf__*`, `bpf_core_*`, `bpf_linker__*`), `json_writer.h` only indirectly via shared CLI infrastructure, and `skel_internal.h` concepts from `main.h`.
- Integration role: this is the codegen bridge between compiled `.o` BPF ELF artifacts and generated C headers/runtime loaders used by user space; it also produces reduced BTF blobs for CO-RE deployment.
- Risks: large amount of emitted C is built through `printf`/template strings, so formatting bugs are easy to introduce; memory layout logic for mmapable data sections intentionally assumes 32-bit alignment and needs careful validation; visible `printf("t\tint %s_fd;\n", ident);` in the struct_ops loader-link branch looks like a literal typo; BTF minimization only handles selected BTF kinds and returns errors for unsupported kinds.
- Study notes: trace the two skeleton paths separately (`use_loader` vs normal libbpf skeleton); the `btfgen_record_*` functions encode the relocation-to-minimal-BTF policy and are the highest-value area for understanding CO-RE output semantics.
