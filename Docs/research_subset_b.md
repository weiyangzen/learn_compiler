# Research Subset B: Kernel, GCC, Rust, Runtime, and Build Toolchain

## Scope

This subset covers the non-duplicated `learn_compiler` source trees centered on kernel code, GCC/Rust compiler ecosystems, runtime support, build systems, assemblers, code generators, compiler support tools, and distributed build/cache tooling.

Code-only line budget: `68,889,933` lines.

## Deduplication

The overall two-way plan excludes these `learn_compiler` source trees because matching source trees are already covered in `learn_archlinux` research:

- `sources/glibc` -> `learn_archlinux/sources/base-system/glibc`
- `sources/qemu` -> `learn_archlinux/sources/virtualization-containers/qemu`

`learn_archlinux/Docs/researches/file_research_index.tsv` reported OK rows for the matching source trees, so this plan should not re-research them.

## Included Source Trees

- `sources/linux`
- `sources/gcc`
- `sources/llvm-project/rest`
- `sources/rust`
- `sources/cmake`
- `sources/valgrind`
- `sources/newlib-cygwin`
- `sources/uclibc-ng`
- `sources/cargo`
- `sources/rust-clippy`
- `sources/rust-bindgen`
- `sources/meson`
- `sources/musl`
- `sources/ccache`
- `sources/automake`
- `sources/yasm`
- `sources/nasm`
- `sources/libunwind`
- `sources/sparse`
- `sources/rustfmt`
- `sources/distcc`
- `sources/make`
- `sources/bison`
- `sources/rustup`
- `sources/coccinelle`
- `sources/ninja`
- `sources/rustc_codegen_gcc`
- `sources/pahole`
- `sources/dtc`
- `sources/icecream`
- `sources/pkgconf`
- `sources/flex`
- `sources/gperf`
- `sources/autoconf`
- `sources/libtool`
- `sources/m4`

## LLVM Project Split

For planning purposes, `sources/llvm-project/rest` means every `llvm-project` sub-tree except:

- `sources/llvm-project/llvm`
- `sources/llvm-project/clang`

This includes projects such as MLIR, LLD, LLDB, compiler-rt, libcxx, flang, and related runtimes/tools.

## Why This Group

This subset uses `linux` as the large anchor and groups it with GCC, Rust, build systems, C runtime variants, assemblers, generated-code tooling, static code inspection, compiler caches, and distributed compilation. It is the system build and toolchain production lane: kernel, compilers, build orchestration, runtime support, and compiler-adjacent tooling.

The deduplicated `learn_compiler` code-only corpus is about `134,729,968` lines. A two-way split targets about `67,364,984` lines per subset; this subset is about `68,889,933` lines.

## Research Cron Notes

- Use the `research-cron-builder` code-only scope.
- Preserve source-tree-aligned final artifacts under `Docs/researches/<source_path>_research.md`.
- Keep grouped prompts at or below `262144` bytes unless the final runner explicitly changes `GROUP_LIMIT_BYTES`.
- Chunk oversized files instead of sampling them.
- Do not mark the subset complete until per-file and folder-level indexes are OK.
