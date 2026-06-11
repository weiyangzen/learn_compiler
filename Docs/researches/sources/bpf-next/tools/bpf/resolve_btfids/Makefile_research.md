# Research: sources/bpf-next/tools/bpf/resolve_btfids/Makefile

Source group: `group-004417-432078b6e5b9`
Grouped report: `Docs/researches/groups/group-004417-432078b6e5b9_research.md`

## `sources/bpf-next/tools/bpf/resolve_btfids/Makefile`
- Purpose: host-build recipe for `resolve_btfids`, including private builds of libbpf and libsubcmd plus libelf/zlib linkage.
- Important symbols/config: `HOST_OVERRIDES`, `OUTPUT`, `LIBBPF_SRC`, `SUBCMD_SRC`, `BPFOBJ`, `SUBCMDOBJ`, `HOSTCFLAGS_resolve_btfids`, `LIBELF_LIBS`, `ZLIB_LIBS`.
- Dependencies/integration: builds as a host tool, not target kernel code. It relies on `tools/build/Makefile.include`, pkg-config for `libelf`/`zlib`, and install-header steps from libbpf/subcmd.
- Risks/study notes: static linking path differs from dynamic via `EXTRA_LDFLAGS`; header install and output-directory assumptions matter for out-of-tree builds. Good starting point for understanding how kernel host tools vendor their dependencies.
