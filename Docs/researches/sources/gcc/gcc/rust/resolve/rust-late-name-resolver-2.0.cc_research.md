# Research: sources/gcc/gcc/rust/resolve/rust-late-name-resolver-2.0.cc

## Purpose
This file implements the late phase of the new resolver. It resolves ordinary value, type, label, and visibility uses after early macro/import handling is complete, and it records usage-to-definition mappings needed by later compiler phases.

## Important APIs/Data Structures
- `Late::go(AST::Crate&)`: entry point that also initializes builtin type context.
- Visitor overrides for binding-producing constructs (`LetStmt`, `WhileLetLoopExpr`, `ForLoopExpr`, `MatchArm`, `IdentifierPattern`, `AltPattern`, `SelfParam`, closure params).
- Visitor overrides for use sites (`IdentifierExpr`, `PathInExpression`, `TypePath`, `Visibility`, `BreakExpr`, `ContinueExpr`, `LoopLabel`, struct-expression forms, generic args).
- Helper state: `funny_error` for the Easter egg path and `block_big_self` for impl self-type validation.
- Shared binding helper `visit_identifier_as_pattern(...)`.

## Control Flow
`go(...)` first calls `Builtins::setup_type_ctx()` and then traverses the crate. Pattern-bearing constructs push a `BindingSource` onto `ctx.bindings`, visit patterns, validate duplicate or inconsistent bindings, and insert new shadowable values. Use sites then query `ctx.values`, `ctx.types`, `ctx.labels`, or full `ctx.resolve_path(...)` depending on syntax, emit Rust diagnostics on failure or ambiguity, and record successful resolutions with `ctx.map_usage(...)`. Closures additionally snapshot currently visible values as captures.

## Dependencies
The file depends on AST and expression definitions, `NameResolutionContext`, builtin setup helpers, type-checking context headers, `Analysis::Mappings`, diagnostics, the default resolver base, and the custom ICE finalizer.

## Integration Points
This pass consumes the namespace state established by `TopLevel` and `Early`, writes the final usage map that later passes inspect, seeds closure captures into `Analysis::Mappings`, and initializes builtin type entries required by type checking.

## Risks
Several comments acknowledge unresolved semantics around captures, labels, and function-item environment access. Closure capture collection currently copies every visible value from the current rib, which is simple but may over-approximate. The intentional `break rust` / `break gcc` ICE path and the `block_big_self` special case are both policy-sensitive behavior embedded directly in resolution.

## Test/Build Signals
The file emits many specific Rust diagnostics (`E0412`, `E0425`, `E0426`, `E0433`, `E0659`, `E0128`) and uses assertions on invariants such as label insertion and or-binding lookup. There are no local self-tests, so semantic coverage depends on end-to-end resolver and type-checking tests.
