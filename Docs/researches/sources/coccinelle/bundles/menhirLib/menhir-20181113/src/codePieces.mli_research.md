# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/codePieces.mli

## Purpose
This interface exposes the shared naming and fragment-building conventions used by Menhir’s code generators.

## Important APIs/Data Structures
- Public constants cover generated variable names and position-variable conventions.
- Type helpers expose semantic-value typing for terminals, nonterminals, and symbols.
- Pattern helpers expose token destructuring APIs.
- `errorval`, `basics`, and `mbasics` expose the shared exception/token scaffolding.

## Control Flow
The interface is purely declarative; callers use these helpers while assembling larger IL programs.

## Dependencies
It opens `IL` and `Grammar`, and references `UnparameterizedSyntax.grammar`.

## Integration Points
The signature documents the conventions that `codeBackend` and the table backend both rely on, especially around parser environment names and token constructors.

## Risks
This is a contract-heavy interface: downstream correctness depends on all generated code sharing these exact names and helper semantics.

## Test/Build Signals
Contract tests should cover naming stability and agreement between semantic-value helpers and the actual generated token/nonterminal types.
