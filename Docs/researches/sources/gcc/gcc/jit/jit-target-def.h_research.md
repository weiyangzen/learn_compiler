# Research: sources/gcc/gcc/jit/jit-target-def.h

## Purpose
This header supplies default initializer context for JIT target hooks by pulling in the generated/default hook-definition machinery. It is a thin configuration include rather than a standalone implementation file.

## Important APIs/data structures
- Includes `jit/jit-target-hooks-def.h`, `tree.h`, and `hooks.h`.
- Its role is to provide default hook initializers that pair with `jit-target.def`/`jit-target.h`.

## Control flow
There is no runtime control flow. The file participates entirely in compile-time hook-vector assembly.

## Dependencies
- GCC target hook infrastructure via `hooks.h`.
- GCC tree definitions via `tree.h`.
- JIT-specific target hook defaults via `jit/jit-target-hooks-def.h`.

## Integration points
- Used when constructing the JIT target hook vector so targets can inherit defaults and override selectively.
- Sits in the same macro-driven pipeline as `jit-target.def` and the external `targetjitm` instance.

## Risks
- Because it is pure include glue, breakage tends to come from hook-macro contract changes elsewhere.
- Hidden transitive dependencies make it easy to underestimate how much surrounding target infrastructure this header assumes.

## Test/build signals
- Build success of macro-expanded target hook structures is the primary signal.
- No runtime code exists here; failures would surface as compile or link errors when the hook vector is instantiated.
