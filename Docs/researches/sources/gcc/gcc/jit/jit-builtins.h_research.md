# Research: sources/gcc/gcc/jit/jit-builtins.h

## Purpose
`jit-builtins.h` declares the builtin-management interface shared between recording and playback in libgccjit. It defines the generated enum spaces for builtin type signatures and builtin attributes, then exposes `builtins_manager`, the stateful object responsible for caching builtin types/functions and emitting playback attribute trees.

## Important APIs/Data Structures
- `enum jit_builtin_type` is generated from `builtin-types.def` and names every primitive, pointer, and function signature shape libgccjit knows how to reconstruct.
- `enum built_in_attribute` is generated from `builtin-attrs.def` and names the attribute tree fragments used by GCC builtin declarations.
- `class builtins_manager` exposes:
  - `get_builtin_function(const char *name)`
  - `get_class(enum built_in_function builtin_id)`
  - `implicit_p(enum built_in_function builtin_id)`
  - `get_attrs_tree(...)`
  - `ensure_optimization_builtins_exist()`
  - `finish_playback()`
- Internal caches:
  - `recording::type *m_types[BT_LAST]`
  - `recording::function *m_builtin_functions[END_BUILTINS]`
  - `tree m_attributes[ATTR_LAST]`

## Control Flow
The header describes a two-phase use model. On the recording side, callers ask the manager for builtin functions by name; the manager lazily constructs and caches recording function/type objects. On the playback side, callers query builtin class/implicitness and request attribute trees for a builtin id or raw attribute enum. `finish_playback()` then resets playback-only cached state so the same manager can safely be reused by a later compile.

## Dependencies
- [`jit-common.h`](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/jit/jit-common.h) for namespace declarations and recording/playback forward declarations.
- GCC builtin enums like `built_in_function`, `built_in_class`, and `tree`.
- Generated GCC definition files `builtin-types.def` and `builtin-attrs.def`.

## Integration Points
- [`jit-builtins.cc`](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/jit/jit-builtins.cc) provides the full implementation.
- [`jit-playback.h`](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/jit/jit-playback.h) exposes `playback::context::get_builtins_manager()` so replay logic can attach builtin declarations correctly.
- [`jit-common.h`](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/jit/jit-common.h) forward-declares `builtins_manager`, making it part of the core JIT object graph.

## Risks
- The array-backed caches depend on generated enum ordering staying aligned with GCC core tables; mismatches would produce silent corruption rather than type-safe failures.
- Because this interface spans both recording and playback lifetimes, callers must respect the split between GC-managed playback trees and longer-lived recording objects.
- The header exposes partial builtin support without encoding which enum members are actually implemented; unsupported ids only fail at runtime.

## Test/Build Signals
- Build-time signal: successful compilation requires generated definition files to be available and consistent with the surrounding GCC version.
- Interface signal: any change to builtin enum generation or cache sizing affects both implementation and all playback/recording callers.
- Reuse signal: multi-compile contexts rely on `finish_playback()` semantics described here to avoid dangling playback tree references.
