# Research: sources/gcc/gcc/config/riscv/riscv-vector-builtins-types.def

## Purpose

This file is a canonical X-macro inventory for GCC's RISC-V vector builtin type system. It does not define functions or runtime behavior. Its job is to centralize the list of RVV vector, mask, reinterpretation, widening, LMUL-filtered, tuple, crypto, and specialty type families so other builtin-generation code can include the same source list with different macro definitions and generate consistent declarations, tables, or registrations.

## Important APIs/Data Structures

The main interface is a large set of consumer-supplied macro hooks, all shaped like `DEF_RVV_*_OPS(TYPE, REQUIRE)`. The file first installs empty fallback definitions with `#ifndef`, then emits many invocations of those hooks.

Important macro families include:

- Base scalar-kind inventories: `DEF_RVV_I_OPS`, `DEF_RVV_U_OPS`, `DEF_RVV_F_OPS`, `DEF_RVV_B_OPS`
- Widening and extension inventories: `DEF_RVV_WEXTI_OPS`, `DEF_RVV_QEXTI_OPS`, `DEF_RVV_OEXTI_OPS`, `DEF_RVV_WEXTU_OPS`, `DEF_RVV_QEXTU_OPS`, `DEF_RVV_OEXTU_OPS`, `DEF_RVV_WEXTF_OPS`
- Conversion inventories: `DEF_RVV_CONVERT_I_OPS`, `DEF_RVV_CONVERT_U_OPS`, `DEF_RVV_WCONVERT_I_OPS`, `DEF_RVV_WCONVERT_U_OPS`, `DEF_RVV_WCONVERT_F_OPS`
- Shape and capability subsets: `DEF_RVV_FULL_V_I_OPS`, `DEF_RVV_FULL_V_U_OPS`, `DEF_RVV_WI_OPS`, `DEF_RVV_WU_OPS`, `DEF_RVV_WF_OPS`, `DEF_RVV_LMUL1_OPS`, `DEF_RVV_LMUL2_OPS`, `DEF_RVV_LMUL4_OPS`
- Reinterpretation subsets: `DEF_RVV_EEW8_INTERPRET_OPS` through `DEF_RVV_EEW64_INTERPRET_OPS`, `DEF_RVV_BOOL1_INTERPRET_OPS` through `DEF_RVV_BOOL64_INTERPRET_OPS`, and the signed/unsigned LMUL1 reinterpret groups
- Tuple and specialty subsets: `DEF_RVV_TUPLE_OPS`, `DEF_RVV_CRYPTO_SEW32_OPS`, `DEF_RVV_CRYPTO_SEW64_OPS`, `DEF_RVV_QMACC_OPS`, `DEF_RVV_XFQF_OPS`, `DEF_RVV_X2_U_OPS`, `DEF_RVV_X2_WU_OPS`, `DEF_RVV_Q_OPS`, `DEF_RVV_QU_OPS`, `DEF_RVV_F16_OPS`

The core data structure is implicit: an ordered stream of `(TYPE, REQUIRE)` records. `TYPE` is an RVV typedef such as `vint32m1_t`, `vfloat16mf2_t`, `vbool8_t`, or tuple types like `vuint32m1x4_t`. `REQUIRE` is a feature gate expression such as `0`, `RVV_REQUIRE_ELEN_64`, `RVV_REQUIRE_ELEN_FP_16`, `RVV_REQUIRE_ELEN_FP_32`, `RVV_REQUIRE_ELEN_FP_64`, `RVV_REQUIRE_ELEN_BF_16`, or `RVV_REQUIRE_FULL_V`.

## Control Flow

The file's control flow is purely preprocessor-driven and has three phases:

1. Define default no-op versions of every supported `DEF_RVV_*` macro so consumers can define only the families they care about.
2. Emit the type inventory by invoking each family macro once per eligible type.
3. `#undef` every macro hook at the end so the includer gets a clean preprocessor state.

Within the emission phase, there is no branching logic. Eligibility is encoded statically by whether a type appears in a given family and by the associated `REQUIRE` mask. The same physical type often appears in multiple families because one type can participate in base operations, widening operations, reinterpretation, tuple formation, and feature-specific builtin sets at the same time.

The ordering also carries meaning. Families start with broad signed/unsigned/float/bool inventories, then move into widening and conversion subsets, reinterpretation subsets grouped by effective element width and boolean masks, VLMUL-extension subsets (`X2` through `X64`), LMUL-specific subsets, large tuple inventories, and finally narrower specialty groups for crypto and select instruction classes.

## Dependencies

This file depends entirely on external definitions:

- RVV typedef names such as `vint8mf8_t`, `vuint64m8_t`, `vbfloat16m2_t`, and tuple typedefs like `vfloat32m1x6_t`
- Requirement macros such as `RVV_REQUIRE_ELEN_64`, `RVV_REQUIRE_ELEN_FP_16`, `RVV_REQUIRE_ELEN_FP_32`, `RVV_REQUIRE_ELEN_FP_64`, `RVV_REQUIRE_ELEN_BF_16`, and `RVV_REQUIRE_FULL_V`
- Consumer macro definitions for whichever `DEF_RVV_*_OPS` families the includer wants to materialize

Because of that, this `.def` file is not meaningful as a standalone compilation unit. It is source material for other code-generation passes in the RISC-V builtin implementation.

## Integration Points

Integration is through repeated inclusion with different macro meanings. A consumer defines one or more `DEF_RVV_*_OPS(TYPE, REQUIRE)` macros, includes this file, and lets the preprocessor expand the canonical inventory into a target representation.

Typical integration expectations implied by this file are:

- The includer must understand the uniform `(TYPE, REQUIRE)` signature.
- The includer must interpret `REQUIRE` as a feature gate when deciding whether to expose or register builtins.
- The includer can rely on one shared source of truth for all RVV type families instead of hardcoding separate lists.
- The includer benefits from the trailing `#undef` block, which prevents macro leakage into later `.def` inclusions.

## Risks

- Silent omission risk: if a consumer forgets to define a needed hook, the default no-op definition suppresses output without an error.
- Consistency risk: many related families repeat similar type ladders, so adding or removing a type requires coordinated edits across multiple sections.
- Feature-gating risk: a wrong `REQUIRE` mask can expose a builtin on unsupported hardware or hide one that should exist.
- Ordering risk: downstream code that depends on stable emission order could change behavior if entries are reordered.
- Coverage risk: the reinterpretation, tuple, and VLMUL-extension sections encode subtle eligibility boundaries; those are easy to break during manual maintenance.

## Test/Build Signals

This file has no local executable tests, so validation is indirect.

- Preprocessor or compile failures would show up if a referenced RVV typedef or `RVV_REQUIRE_*` macro is missing, or if a consumer macro expands into invalid syntax.
- Behavioral regressions would more likely surface as missing, duplicated, or wrongly gated generated builtins in downstream RISC-V vector builtin code.
- The large `#undef` footer is itself a build hygiene signal; if it becomes incomplete, later `.def` consumers may fail in confusing ways due to stale macro definitions.
- The strongest signal of correctness is successful downstream generation and compilation of builtin tables covering integer, floating-point, boolean, tuple, reinterpretation, widening, and specialty instruction families.
