# Research: sources/binutils-gdb/binutils/srconv.c

Source group: `group-000162-12f4bb094aea`
Grouped report: `Docs/researches/groups/group-000162-12f4bb094aea_research.md`

## `sources/binutils-gdb/binutils/srconv.c`
- Purpose: convert COFF object files into Hitachi Sysroff OM/LM format while attempting to preserve debug information.
- Important symbols: output pipeline `wr_module()` with `wr_cs()`/`wr_hd()`/`wr_unit_info()`/`wr_object_body()`/`wr_debug()`/`wr_tr()`, record writers like `wr_sc()`/`wr_ob()`/`wr_rl()`, debug tree walkers `walk_tree_symbol()`/`walk_tree_type()`/`walk_tree_scope()`, and `prescan()` for converting commons into section-backed definitions.
- Dependencies: BFD, `coffgrok.h` parsed COFF tree, `sysroff.h`, generated swap helpers from the included `sysroff.c`, `libcoff`, and plain `FILE *` output.
- Integration role: specialized standalone translator, not general binutils infrastructure; it consumes COFF symbol/type/line tables and emits Sysroff records directly.
- Risks and study notes: architecture support is hard-coded to H8/300 variants and SH; many constants are fixed or ancient (`DATE`, register tables, record sizes, 20k-element ID arrays); output generation is manual and fragile, with many `fatal()` paths and minimal validation; `quick` is obsolete, and `prescan()` mutates common symbols unless `-n` is used.
