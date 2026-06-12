# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/version.ml

## Purpose
Carries the Menhir library version string as a tiny generated-or-curated source module.

## Important APIs/Data Structures
- Single binding: `version = "20181113"`.

## Control Flow
There is no runtime logic. Consumers read a constant string.

## Dependencies
None beyond the OCaml language itself.

## Integration Points
Useful for embedding version metadata in diagnostics, generated files, or compatibility checks elsewhere in the Menhir codebase.

## Risks
The only real risk is version drift if the source snapshot changes but this constant is not updated.

## Test/Build Signals
Build signal is trivial compilation. Any version-sensitive test or packaging logic that checks the exported string would catch mismatches.
