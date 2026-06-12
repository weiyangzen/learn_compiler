# Research: sources/gcc/gcc/config/loongarch/loongarch-builtins.cc

## Purpose
This translation unit implements the LoongArch GCC target hook layer for machine-dependent builtins. It declares the builtin catalog, derives frontend-visible function signatures from `loongarch-ftypes.def`, registers builtin declarations during target initialization, and lowers builtin calls into RTL patterns for scalar, LSX, and LASX instructions.

## Important APIs/data structures
- `enum loongarch_function_type`: generated from `loongarch-ftypes.def`; indexes cached function type objects.
- `enum loongarch_builtin_type`: classifies lowering strategy as direct, no-target direct, LSX/LASX, or compare-and-branch expansion.
- `struct loongarch_builtin_description`: central builtin descriptor with `icode`, frontend name, lowering kind, function type, and availability predicate.
- `loongarch_builtins[]`: large static descriptor table covering scalar LoongArch, LSX, and LASX builtin families.
- `loongarch_builtin_decls[]`: GTY-managed declaration cache keyed by descriptor index.
- `loongarch_get_builtin_decl_index[]`: reverse map from `enum insn_code` to descriptor index.
- `loongarch_init_builtins()`: `TARGET_INIT_BUILTINS` hook that registers `__float128` and all machine-dependent builtins.
- `loongarch_builtin_decl()`: `TARGET_BUILTIN_DECL` hook used by generic GCC code to recover builtin declarations.
- `loongarch_expand_builtin()`: `TARGET_EXPAND_BUILTIN` dispatcher.
- `loongarch_atomic_assign_expand_fenv()`: `TARGET_ATOMIC_ASSIGN_EXPAND_FENV` implementation using FCSR move builtins.
- `loongarch_build_builtin_va_list()`: returns `ptr_type_node` for `TARGET_BUILTIN_VA_LIST`.

## Control flow
Initialization starts in `loongarch_init_builtins()`. The file first lazily materializes vector, volatile pointer, and function type nodes through helpers such as `loongarch_builtin_vector_type()` and `loongarch_build_function_type()`. It then iterates over `loongarch_builtins[]`, creates one builtin declaration per descriptor with `add_builtin_function`, stores the declaration in `loongarch_builtin_decls[]`, and seeds the reverse lookup table by `icode`.

Lowering starts in `loongarch_expand_builtin()`. The hook fetches the descriptor via `DECL_MD_FUNCTION_CODE`, rejects unavailable builtins through the descriptor’s predicate, and dispatches according to `builtin_type`. Direct forms go through `loongarch_expand_builtin_direct()`, which maps call arguments to `expand_operand`s and handles special synthetic operands for reciprocal instructions and 128/256-bit extract/insert helpers. The final instruction selection path is `loongarch_expand_builtin_insn()`, which rewrites immediates into replicated constant vectors, swaps operands for interleave-style builtins to match RTL conventions, validates lane/immediate ranges, and invokes `maybe_expand_insn()`. Compare-and-branch builtins take a separate path through `loongarch_expand_builtin_lsx_test_branch()`, which emits labels, a conditional branch, and a booleanized `SImode` result.

`loongarch_atomic_assign_expand_fenv()` builds trees that save FCSR, clear exception bits, restore the original FCSR, and call `__atomic_feraiseexcept`, but only when `TARGET_HARD_FLOAT_ABI` is true.

## Dependencies
- Generated prototype catalog from `config/loongarch/loongarch-ftypes.def`.
- GCC backend APIs from `backend.h`, `rtl.h`, `optabs.h`, `recog.h`, `emit-rtl.h`, `expr.h`, `fold-const.h`, and related headers.
- Target state and feature predicates exposed via `target.h`, `tm_p.h`, and LoongArch macros such as `ISA_HAS_LSX`, `ISA_HAS_LASX`, and `ISA_HAS_FRECIPE`.
- MD-generated `enum insn_code` values like `CODE_FOR_loongarch_*`, `CODE_FOR_lsx_*`, and `CODE_FOR_lasx_*`.
- Language hooks for builtin type registration and declaration creation.

## Integration points
- Supplies LoongArch implementations for GCC target hooks: builtin initialization, builtin lookup, builtin expansion, floating-point environment expansion, and builtin `va_list` shape.
- Consumes the function prototype inventory from `loongarch-ftypes.def`; adding a new builtin usually requires synchronizing the prototype enum and descriptor table.
- Ties frontend builtin names such as `__builtin_loongarch_*`, `__builtin_lsx_*`, and `__builtin_lasx_*` to machine descriptions through `enum insn_code`.
- Uses the same FCSR access builtins it registers to implement atomic floating-point environment handling.

## Risks
- The descriptor table is manually curated and very large; mismatches between builtin name, function type, availability predicate, and `icode` would compile cleanly but fail during expansion or produce wrong diagnostics.
- `loongarch_get_builtin_decl_index` is only meaningful for covered `icode` values; stale mappings are possible if descriptors are removed or instruction codes change.
- Immediate range validation is handwritten for many opcode groups. Missing a case or using the wrong range would silently accept invalid arguments or reject valid ones.
- Several vector builtins rely on operand swapping or synthetic masks to reconcile ISA operand order with GCC vector RTL conventions; these are high-regression areas if instruction semantics evolve.
- Availability predicates depend on target-global feature macros. If target option recomputation is incomplete elsewhere, builtins could appear enabled or disabled incorrectly.

## Test/build signals
- The file includes `gt-loongarch-builtins.h`, indicating GCC’s GC/type machinery tracks the builtin declaration arrays; a successful generator/build pipeline must produce that header.
- `gcc_assert`, `gcc_unreachable`, and explicit `error`/`error_at` calls show expected failure modes during bootstrap or testsuite coverage.
- Build correctness depends on generated `enum insn_code` entries from machine descriptions matching the hard-coded descriptor table aliases and `#define` remappings near the builtin list.
- Runtime-facing signals are mostly target tests that exercise builtin parsing and expansion for hard-float, LSX, LASX, and ISA-evolution feature gating.
