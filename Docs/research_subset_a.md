# Research Subset A: BPF, Observability, LLVM/Clang, and Binary Tooling

## Scope

This subset covers the non-duplicated `learn_compiler` source trees centered on eBPF, tracing, profiling, observability, LLVM/Clang, binary tooling, ABI analysis, linker behavior, package metadata, and ELF/debug metadata.

Code-only line budget: `65,840,035` lines.

## Deduplication

The overall two-way plan excludes these `learn_compiler` source trees because matching source trees are already covered in `learn_archlinux` research:

- `sources/glibc` -> `learn_archlinux/sources/base-system/glibc`
- `sources/qemu` -> `learn_archlinux/sources/virtualization-containers/qemu`

`learn_archlinux/Docs/researches/file_research_index.tsv` reported OK rows for the matching source trees, so this plan should not re-research them.

## Included Source Trees

- `sources/bpf-next`
- `sources/bcc`
- `sources/bpftool`
- `sources/bpftrace`
- `sources/libbpf`
- `sources/perfetto`
- `sources/babeltrace`
- `sources/lttng-tools`
- `sources/lttng-ust`
- `sources/lttng-modules`
- `sources/systemtap`
- `sources/sysprof`
- `sources/llvm-project/llvm`
- `sources/llvm-project/clang`
- `sources/binutils-gdb`
- `sources/libabigail`
- `sources/mold`
- `sources/pkg-config`
- `sources/elfutils`

## Why This Group

This subset uses `bpf-next` as the large anchor and keeps the BPF, tracing, profiling, and observability ecosystem together. LLVM/Clang, binutils/GDB, libabigail, mold, pkg-config, and elfutils are included to balance the two-way split while keeping a defensible technical relationship: these tools overlap around compiled artifacts, symbols, debug information, ABI surfaces, linking, and binary inspection.

The deduplicated `learn_compiler` code-only corpus is about `134,729,968` lines. A two-way split targets about `67,364,984` lines per subset; this subset is about `65,840,035` lines.

## Research Cron Notes

- Use the `research-cron-builder` code-only scope.
- Preserve source-tree-aligned final artifacts under `Docs/researches/<source_path>_research.md`.
- Keep grouped prompts at or below `262144` bytes unless the final runner explicitly changes `GROUP_LIMIT_BYTES`.
- Chunk oversized files instead of sampling them.
- Do not mark the subset complete until per-file and folder-level indexes are OK.
