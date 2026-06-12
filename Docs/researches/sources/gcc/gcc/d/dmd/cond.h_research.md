# Research: sources/gcc/gcc/d/dmd/cond.h

## Purpose
This header defines AST nodes for conditional compilation constructs: debug conditions, version conditions, static if conditions, and static foreach expansion metadata.

## Important APIs/data structures
- `enum Include`: tri-state inclusion cache.
- `class Condition : public ASTNode`: base with `Loc loc` and `Include inc`.
- `class DVCondition`, `DebugCondition`, `VersionCondition`, `StaticIfCondition`
- `class StaticForeach`: carries either `ForeachStatement` or `ForeachRangeStatement` plus expansion flag.
- Static helpers:
  - `DebugCondition::addGlobalIdent`
  - `VersionCondition::addGlobalIdent`
  - `VersionCondition::addPredefinedGlobalIdent`

## Control flow
Conditions start unevaluated (`INCLUDEnotComputed`) and are later resolved by semantic logic, with specialized nodes capturing identifier-based or expression-based condition forms. Static foreach is modeled separately as expansion state rather than a simple boolean condition.

## Dependencies
- `ast_node.h`, `globals.h`, `visitor.h`
- References to `Expression`, `Identifier`, `Module`, `Scope`, and foreach statement classes.

## Integration points
- `attrib.h` uses `Condition` in `ConditionalDeclaration` and `StaticForeach` in `StaticForeachDeclaration`.
- `decl.cc` consults version conditions to mark when emitted functions are inside `version(unittest)` regions.

## Risks
- Cached inclusion state can become stale if semantic context changes unexpectedly.
- Global version/debug identifiers are shared process state and can affect multiple modules.

## Test/build signals
- Signals come from correct conditional inclusion/exclusion, especially `version(unittest)` and static-if behavior.
- Regressions show up as missing declarations, wrongly compiled unittest code, or static-foreach expansion failures.
