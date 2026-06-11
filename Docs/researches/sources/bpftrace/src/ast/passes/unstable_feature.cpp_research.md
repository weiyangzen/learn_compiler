# Research: sources/bpftrace/src/ast/passes/unstable_feature.cpp

Source group: `group-004691-b2c47bf976bb`
Grouped report: `Docs/researches/groups/group-004691-b2c47bf976bb_research.md`

## `sources/bpftrace/src/ast/passes/unstable_feature.cpp`
- Purpose: AST pass that warns/errors when scripts use gated unstable features.
- Important symbols: `UnstableFeature` visitor, feature labels (`MAP_DECL`, `IMPORTS`, `TSERIES`, `ADDR`, `TYPEINFO`, `DW_USTACK`), helpers `get_warning()`, `get_error()`, `check_unstable_*()`, and `CreateUnstableFeaturePass()`.
- Dependencies: `BPFtrace` config flags such as `unstable_import`, `unstable_addr`, `unstable_tseries`, `unstable_typeinfo`, `unstable_dw_ustack`; `HAVE_DW_UNWIND` compile-time gate.
- Integration role: policy enforcement pass before execution; it does not rewrite AST, only emits diagnostics/log warnings.
- Risks:
  - Warnings use global logging instead of source-attached diagnostics, intentionally reducing noise but also losing precise locations.
  - `dw_ustack` has both build-time and config-time gating, so support depends on binary capabilities as well as runtime config.
