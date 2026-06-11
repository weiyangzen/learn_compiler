# Research: sources/bpf-next/tools/lib/bpf/linker.c

Source group: `group-004427-1fb88b2982ce`
Grouped report: `Docs/researches/groups/group-004427-1fb88b2982ce_research.md`

## `sources/bpf-next/tools/lib/bpf/linker.c`
- Purpose: implements libbpf’s static BPF object linker, merging multiple relocatable BPF ELF objects into one final ELF with consolidated sections, symbols, relocations, `.BTF`, and `.BTF.ext`.
- Important symbols/configuration: core structs `src_sec`, `src_obj`, `glob_sym`, `dst_sec`, `bpf_linker`; public APIs `bpf_linker__new*`, `bpf_linker__add_*`, `bpf_linker__finalize`, `bpf_linker__free`; many sanity-check and append/finalize helpers.
- Dependencies: libelf, `btf.h`, `strset.h`, `libbpf_internal.h`, Linux BTF and ELF definitions, memfd/syscalls.
- Integration role: backs the public linker APIs declared in `libbpf.h`; it is responsible for ABI-relevant object-file rewriting, symbol resolution, and BTF/BTF.ext reconstruction.
- Risks: this code is highly invariant-driven. It rejects incompatible section metadata, conflicting strong globals, malformed relocations/BTF, mixed endianness, and mismatched `.BTF.ext` record sizes. Extern/global resolution depends on precise BTF matching, including special handling for `.maps` definitions.
- Study notes: the most important concepts are section dedup/extension, symbol remapping (`sym_map`), BTF type remapping (`btf_type_map`), extern resolution via BTF rather than just ELF symbols, and final BTF dedup before emitting output sections.
