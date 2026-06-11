# Research: sources/bpftrace/src/ast/passes/config_analyser.cpp

Source group: `group-004689-a486bbd62612`
Grouped report: `Docs/researches/groups/group-004689-a486bbd62612_research.md`

## `sources/bpftrace/src/ast/passes/config_analyser.cpp`
- Purpose: applies `config = { ... }` assignments from the AST into the live `BPFtrace` config object.
- Important symbols: `ConfigAnalyser::visit(AssignConfigVarStatement&)` warns for `DEPRECATED_CONFIGS`, calls `config_->set()` via `std::visit`, and loops on `RenameError` so renamed keys can still land on the current config name.
- Dependencies/integration: depends on AST assignment nodes, `BPFtrace`, and config error handling; `CreateConfigPass()` also calls `config_->load_environment()` after AST-config application.
- Risks/study notes: this pass mutates runtime configuration during analysis, so later passes observe the updated config. Rename handling is iterative, which supports chained renames, but all error reporting is attached back to the originating AST node.
