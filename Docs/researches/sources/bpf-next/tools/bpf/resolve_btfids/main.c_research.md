# Research: sources/bpf-next/tools/bpf/resolve_btfids/main.c

Source group: `group-004417-432078b6e5b9`
Grouped report: `Docs/researches/groups/group-004417-432078b6e5b9_research.md`

## `sources/bpf-next/tools/bpf/resolve_btfids/main.c`
- Purpose: resolves `__BTF_ID__...` symbols inside `.BTF_ids`, patches IDs, emits raw `.BTF`/`.BTF.base` blobs, and can patch a `.BTF_ids` blob back into an ELF.
- Important symbols: ELF scan/patch pipeline `elf_collect() -> symbols_collect() -> load_btf() -> btf2btf() -> finalize_btf() -> symbols_resolve() -> symbols_patch()`. Data structures `struct object`, `struct btf_id`, `struct btf2btf_context`, and kfunc implicit-arg rewrite logic are central.
- Dependencies/integration: uses libelf, libbpf BTF APIs, kernel RB trees/zalloc helpers, and parse-options. It is build-time tooling for kernel/BPF objects that embed `.BTF_ids`.
- Risks/study notes: endianness handling of `.BTF_ids` is explicit and easy to miss; set/set8 sorting mutates raw section data; warnings can be promoted to fatal. The newer `btf2btf()` path is especially important: it rewrites BTF for kfuncs with `KF_IMPLICIT_ARGS`, so this tool now affects both ID resolution and emitted BTF semantics.
