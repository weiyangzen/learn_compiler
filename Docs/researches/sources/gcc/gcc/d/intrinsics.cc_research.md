# Research: sources/gcc/gcc/d/intrinsics.cc

## Purpose
`intrinsics.cc` is the D frontend's intrinsic recognition and lowering layer. It identifies frontend `FuncDeclaration` nodes that correspond to compiler-known D intrinsics, annotates the generated GCC `FUNCTION_DECL` with `DECL_INTRINSIC_CODE`, and lowers calls into GCC builtins, internal functions, or explicit tree sequences during IR generation. It also prevents indirect use of intrinsic-only entry points when no runtime fallback exists.

## Important APIs/data structures
- `struct intrinsic_decl`: table row describing one intrinsic by D-facing name/module/signature decoration, optional GCC builtin code, CTFE-only status, and whether a D runtime fallback exists.
- `intrinsic_decls[]`: generated from `intrinsics.def`; this is the canonical local lookup table used by recognition and lowering.
- `maybe_set_intrinsic(FuncDeclaration *decl)`: scans the table, matches name/module/deco, marks the GCC decl as builtin/intrinsic, and sets CTFE eligibility.
- `maybe_expand_intrinsic(tree callexp)`: main lowering dispatcher. It inspects the callee's intrinsic code and rewrites the call when appropriate.
- `maybe_reject_intrinsic(tree fndecl)`: enforces that intrinsic-only declarations are directly called rather than referenced indirectly.
- Specialized expanders such as `expand_intrinsic_bsf`, `expand_intrinsic_bt`, `expand_intrinsic_checkedint`, `expand_intrinsic_vec_shufflevector`, `expand_volatile_load`, and `expand_intrinsic_vec_load_unaligned`.
- Validation helpers `maybe_warn_intrinsic_mismatch`, `warn_mismatched_return_type`, and `warn_mismatched_argument`: these guard template/vector intrinsics whose D declarations alone are not enough to guarantee backend-safe shapes.

## Control flow
`maybe_set_intrinsic` runs during symbol setup. It ignores non-candidate declarations, forces the frontend builtin marker to `BUILTIN::unimp`, then matches against `intrinsic_decls[]` using the D identifier, explicit module declaration, and mangled function type deco. Templated intrinsics recover the underlying template member deco before comparison. On match, it forces symbol creation if needed, marks body-less intrinsics as `BUILT_IN_FRONTEND`, sets the frontend CTFE builtin classification for eligible cases, optionally marks CTFE-only builtins, and stores the intrinsic code on the GCC decl.

At call-lowering time, `maybe_expand_intrinsic` first resolves the callee `FUNCTION_DECL`, skips CTFE-only intrinsics outside semantic processing, and runs `maybe_warn_intrinsic_mismatch`. If validation fails, it deliberately strips builtin status to avoid later builtin folding on an invalid declaration shape. Otherwise it switches on `DECL_INTRINSIC_CODE` and either forwards to a dedicated expander or maps directly to the recorded GCC builtin.

The expanders fall into a few patterns:
- Bit operations: `bsf`, `bsr`, and `popcnt` choose width-specific `__builtin_ctz*`, `__builtin_clz*`, and `__builtin_popcount*` variants.
- Read/modify/write bit test family: `bt/btc/btr/bts` compute element/bit offsets, build masks, optionally mutate memory, and preserve evaluation order with temporaries.
- Floating-point wrappers: `copysign`, `pow`, and many math intrinsics choose the exact builtin variant from argument/result type.
- Variadics: `va_arg` emits `VA_ARG_EXPR`; `va_start` becomes `BUILT_IN_VA_START` after repairing D `ref`/`out` argument shapes.
- Checked arithmetic: `adds/subs/muls/negs` lower to `IFN_*_OVERFLOW`, then merge the overflow flag back into the sticky `ref bool` parameter.
- Volatile and vector intrinsics: these build explicit volatile indirections, `VEC_COND_EXPR`, `VEC_PERM_EXPR`, `IFN_VEC_CONVERT`, or low-alignment load/store trees.

`maybe_reject_intrinsic` is the escape hatch for non-direct use. If an intrinsic has a D runtime fallback it is allowed. Otherwise it tries to substitute an already-declared GCC builtin when possible; failing that, it emits an error that the intrinsic must be directly called.

## Dependencies
- D frontend AST and mangling types from `dmd/declaration.h`, `dmd/expression.h`, `dmd/module.h`, `dmd/template.h`, and `dmd/mangle.h`.
- GCC tree/builtin infrastructure from `tree.h`, `builtins.h`, `langhooks.h`, `fold-const.h`, and `vec-perm-indices.h`.
- D backend glue in `d-tree.h`, especially symbol creation, expression building, conversions, and helper constructors.
- Declarative intrinsic inventory in `intrinsics.def`.

## Integration points
- Symbol setup integrates with the D semantic/codegen boundary through `FuncDeclaration`, `get_symbol_decl`, and builtin flags.
- Expression lowering integrates directly with the statement/expression tree builders used later by gimplification.
- Vector lowering assumes backend support for `VEC_PERM_EXPR`, `IFN_VEC_CONVERT`, rotate tree codes, and overflow internal functions.
- Runtime fallback behavior aligns with library declarations in Phobos/druntime: the fallback bit in `intrinsics.def` decides whether non-direct references are legal.
- CTFE handling is coordinated via `DECL_BUILT_IN_CTFE` and the frontend `decl->builtin` classification.

## Risks
- Recognition depends on exact mangled deco strings. Any drift between compiler expectations and library declarations can silently disable intrinsic recognition or route calls incorrectly.
- Template/vector validation is selective rather than universal; unsupported but superficially similar declarations can reach backend trees unless the mismatch checker covers them.
- Several expanders assert on width assumptions (`ctz/clz/popcount`, vector subparts constants, template arg forms). Target changes or unsupported scalar sizes can convert frontend bugs into ICEs.
- `maybe_reject_intrinsic` relies on fallback metadata staying accurate. A stale `fallback` bit can break address-taking or indirect-call scenarios.
- Volatile and unaligned lowering is tree-level only; target-specific memory model or alignment subtleties are delegated entirely to later GCC passes.

## Test/build signals
- This file is on the critical path for compiling D modules that import `core.bitop`, `core.math`, `core.checkedint`, `core.volatile`, or vector intrinsics.
- Good regression signals include D tests that directly call these intrinsics, take their addresses, use template instantiations, and exercise wrong-signature warnings.
- Build failures are likely to surface as frontend ICEs, builtin mismatch warnings, or wrong-code in optimized math/vector/checked-arithmetic paths.
- Changes here should be validated with D frontend tests under optimization, CTFE-sensitive coverage, and at least one target with vector support.
