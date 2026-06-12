# Research: sources/cmake/Utilities/ast-grep/utils/string-literal.yml

## Purpose
This utility matcher packages a reusable ast-grep sub-rule so multiple higher-level rules can share the same structural concept.

## Important APIs/Data Structures
- Utility matcher metadata: `id=string-literal`, `language=Cpp`.
- `rule:` is the reusable matcher payload referenced by other rules through `matches:`.
- The matcher groups multiple acceptable syntax node kinds under `any:`, effectively acting as a small vocabulary set for higher-level rules.

## Control Flow
- The file has no standalone execution path; ast-grep loads it into the matcher registry and expands references to this `id` when evaluating other rules.

## Dependencies
- It depends on ast-grep’s YAML utility-loader semantics and the C++ parser node names used in the matcher.

## Integration Points
- This matcher is an internal building block for the rules in `Utilities/ast-grep/rules`, reducing repetition and keeping common call/literal patterns centralized.

## Risks
- If the shared matcher is broadened or narrowed incorrectly, every rule that references it changes behavior at once.

## Test/Build Signals
- There is no direct snapshot file for utilities here; their validation happens indirectly through the rule tests that consume them.
