# Research: sources/bpftrace/src/ast/passes/usdt_arguments.cpp

Source group: `group-004691-b2c47bf976bb`
Grouped report: `Docs/researches/groups/group-004691-b2c47bf976bb_research.md`

## `sources/bpftrace/src/ast/passes/usdt_arguments.cpp`
- Purpose: rewrites USDT builtin argument references (`argN`) into explicit local variable assignments calling `usdt_arg(N)`, and auto-imports `stdlib/usdt` when needed.
- Important symbols: `USDTArgumentLift`, `visit(Probe&)`, `visit(Expression&)`, `var()`, `var_decl()`, `CreateUSDTImportPass()`.
- Dependencies: probe type detection (`probetype(...)=ProbeType::usdt`), AST mutation via `ASTContext::make_node`, imports subsystem (`imports.import_any`).
- Integration role:
  - Normalizes USDT argument access so later passes see ordinary variables instead of special builtins.
  - Injects the standard-library support import only if any USDT probe exists.
- Risks:
  - Rewriting uses generated names like `__usdt_arg_<n>`; collisions depend on whether earlier passes reserve/forbid them.
  - `std::stoul(builtin->ident.substr(3))` assumes `argN` format already validated elsewhere.
