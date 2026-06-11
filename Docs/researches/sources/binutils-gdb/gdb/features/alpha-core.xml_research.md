# Research: sources/binutils-gdb/gdb/features/alpha-core.xml

Source group: `group-000303-99bca8a43683`
Grouped report: `Docs/researches/groups/group-000303-99bca8a43683_research.md`

## `sources/binutils-gdb/gdb/features/alpha-core.xml`
Purpose: canonical Alpha core target-description schema. Important symbols/config: enum `dyn_rm_enum`, flags `fpcr_flags`, integer registers, FP registers, `fpcr`, `pc`, unnamed reserved slot, and `unique` PALcode slot. Dependencies/integration: included by `alpha.xml` and compiled into `alpha.c`. Risks/study: one unnamed register preserves historic numbering; field comments explain Alpha-specific FPCR semantics that matter for UI decoding.
