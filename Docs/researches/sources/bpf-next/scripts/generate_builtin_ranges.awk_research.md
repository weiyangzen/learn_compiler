# Research: sources/bpf-next/scripts/generate_builtin_ranges.awk

Source group: `group-004187-c948c2d8fed4`
Grouped report: `Docs/researches/groups/group-004187-c948c2d8fed4_research.md`

## `sources/bpf-next/scripts/generate_builtin_ranges.awk`
- Purpose: generates builtin-module address ranges from `modules.builtin`, `vmlinux.map`, and optionally `vmlinux.o.map`.
- Important flow:
  - Pass 1 builds the set of builtin module names.
  - Pass 2 parses section bases, sizes, anchors, and subsection addends from the linker map, with format-normalization for both GNU ld and LLVM lld.
  - Pass 3 groups contiguous object ranges by builtin module, optionally consulting `vmlinux.o.map` when final linking used `vmlinux.a`.
  - `END` emits sorted anchor/range records.
- Dependencies/integration: inspects `.cmd` files to map objects back to `DKBUILD_MODFILE` or `RUST_MODFILE`. Output is clearly meant for downstream tools that need module ownership of loaded address ranges.
- Risks/study notes: this is a stateful text parser with many format assumptions. The “strip high hex digits” trick for addresses is explicitly justified in comments, so portability depends on kernel address-space conventions.
