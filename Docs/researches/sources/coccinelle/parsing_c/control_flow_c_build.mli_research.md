# Research: sources/coccinelle/parsing_c/control_flow_c_build.mli
## Purpose
Declares the CFG-construction API and the error vocabulary used when lowering `Ast_c` programs into control-flow graphs.

## Important APIs/data structures
- Exposes `'a outer = Outer of 'a | Inner of 'a` to distinguish top-level graphs from nested graphs returned during traversal.
- Exposes `ast_to_control_flow`, `deadcode_detection`, `annotate_loop_nodes`, `error`, `Error`, and `report_error`.

## Control flow
- Interface only; it defines a pipeline of build, annotate, validate, and report.
- The error type makes explicit that CFG construction performs semantic validation, not just structural translation.

## Dependencies
- Depends on `Ast_c`, `Control_flow_c`, and `Common.parse_info`.

## Integration points
- Intended as the handoff from parsed ASTs to all CFG-consuming passes.
- Error constructors such as `GotoCantFindLabel`, `NoEnclosingLoop`, and `Define` are useful integration signals for callers that need to degrade gracefully.

## Risks
- API consumers must be prepared for exceptions rather than total functions.
- The `'a outer` wrapper is simple but non-obvious without context from the implementation.

## Test/build signals
- Strong compile-time contract for a narrow set of functions and error variants.
- Runtime validation depends on diverse input programs that trigger edge cases in loops, switches, gotos, and macro defines.
