## `sources/llvm-project/clang/test/Sema/aarch64-sve-vector-bitwise-ops.c`

- Purpose: negative sema coverage for AArch64 SVE bitwise operators `&`, `|`, `^`, and unary `~`.
- Important symbols: helper functions `and`, `or`, `xor`, `not`; SVE typedefs from `<arm_sve.h>` including signed/unsigned integer vectors, floating vectors, and `svbool_t`.
- Configuration: `// RUN: %clang_cc1 -verify -triple aarch64-none-linux-gnu -target-feature +sve -fsyntax-only %s` with `// REQUIRES: aarch64-registered-target`; this is diagnostic-only, not codegen.
- Visible rules being locked in:
  - Mixed lane-width vector operands are rejected with “do not have the same number of elements”.
  - Integer/`svbool_t` mixing is rejected; for 8-bit vectors the diagnostic emphasizes truncating implicit conversion.
  - Any bitwise op involving floating SVE vectors is rejected as invalid.
  - Unary `~` is rejected for floating vectors.
- Integration role: regression guard for Clang SVE vector type-checking and diagnostic wording in `-verify` tests.
- Risks/study notes:
  - The file is exhaustive but repetitive, so it is brittle against diagnostic wording changes.
  - `not` declares `svfloat32_t f64` rather than `svfloat64_t f64`; the test still checks rejection, but the name/type mismatch reduces clarity.

## `sources/llvm-project/clang/test/Sema/aarch64-sve-vector-compare-ops.c`

- Purpose: exhaustive negative sema coverage for SVE comparison operators `==`, `!=`, `<`, `<=`, `>`, `>=`.
- Important symbols: functions `eq`, `neq`, `lt`, `leq`, `gt`, `geq`; all major SVE element categories are exercised.
- Configuration: same `clang_cc1 -verify`, AArch64 target, `+sve`, and `aarch64-registered-target` requirement.
- Visible rules being locked in:
  - Cross-width vector comparisons fail on element-count mismatch.
  - `svbool_t` is not comparable with arithmetic SVE vectors; diagnostics vary between truncation and element-count mismatch depending on operand widths.
  - Same-width int/float vector comparisons are also rejected, typically via truncating implicit-conversion diagnostics (`i16`/`f16`, `i32`/`f32`, `i64`/`f64`).
  - No positive comparisons are present; this file is purely a rejection matrix.
- Integration role: protects Clang’s SVE-specific operator checking from accidentally allowing generic vector comparisons or changing expected diagnostics.
- Risks/study notes:
  - Very high duplication means maintenance cost is mostly diagnostic churn management.
  - The coverage is broad enough to reveal subtle differences in how Clang diagnoses `svbool_t`, width mismatches, and same-width cross-kind conversions.

## `sources/llvm-project/clang/test/Sema/aarch64-sve-vector-exp-ops.c`

- Purpose: verifies that `__builtin_elementwise_exp` and `__builtin_elementwise_exp2` reject an SVE vector argument.
- Important symbols: `test_exp_vv_i8mf8`, `test_exp2_vv_i8mf8`, each taking `svfloat32_t` and returning the builtin call result.
- Configuration: `clang_cc1 -triple aarch64 -target-feature +sve -disable-O0-optnone -o - -fsyntax-only -verify`; still sema-only.
- Visible rule being locked in: Clang diagnoses SVE `svfloat32_t` as invalid for these elementwise math builtins with “1st argument must be a scalar or vector of floating-point types”.
- Dependencies/integration: relies on `<arm_sve.h>` typedefs and the builtin frontend checker, not on SVE intrinsics.
- Risks/study notes:
  - The diagnostic text is slightly surprising because `svfloat32_t` is visibly floating-point; the test therefore documents a frontend distinction between SVE vectors and the builtin’s accepted vector model.
  - Function suffix `i8mf8` does not match the visible `svfloat32_t` parameter, so naming appears inconsistent.

## `sources/llvm-project/clang/test/Sema/aarch64-sve-vector-log-ops.c`

- Purpose: negative sema checks for `__builtin_elementwise_log`, `log10`, and `log2` with SVE vectors.
- Important symbols: `test_log_vv_i8mf8`, `test_log10_vv_i8mf8`, `test_log2_vv_i8mf8`, all using `svfloat32_t`.
- Configuration: same AArch64 `+sve` `clang_cc1 -verify` setup as the exp test.
- Visible rule being locked in: these elementwise log builtins reject SVE `svfloat32_t` with the same “scalar or vector of floating-point types” diagnostic.
- Integration role: complements the exp/trig/pow files by pinning builtin eligibility rules across math builtin families.
- Risks/study notes:
  - This is another case where SVE vectors are not treated as acceptable “vector of floating-point types” by the builtin checker.
  - The copied-style function naming (`i8mf8`) does not describe the actual SVE type under test.

## `sources/llvm-project/clang/test/Sema/aarch64-sve-vector-pow-ops.c`

- Purpose: negative sema coverage for `__builtin_elementwise_pow` with two SVE vector operands.
- Important symbols: `test_pow_vv_i8mf8(svfloat32_t v)` returning `__builtin_elementwise_pow(v, v)`.
- Configuration: same `clang_cc1 -verify`, AArch64, `+sve`, `-disable-O0-optnone`.
- Visible rule being locked in: even with both operands `svfloat32_t`, the builtin rejects the call and reports the first argument as not being an accepted scalar/vector floating-point type.
- Dependencies/integration: uses `<arm_sve.h>` only for the typedef; exercises builtin semantic validation rather than target lowering.
- Risks/study notes:
  - This single-case test is narrow but strategically useful because `pow` is binary and checks that rejection happens before any type-pair matching.
  - Naming again looks inconsistent with the actual parameter type.

## `sources/llvm-project/clang/test/Sema/aarch64-sve-vector-shift-ops.c`

- Purpose: exhaustive negative sema matrix for SVE shift operators `<<` and `>>`.
- Important symbols: `lshift` and `rshift`; operands cover all SVE integer, floating, and predicate types plus scalar `float`/`double` literals.
- Configuration: `clang_cc1 -verify -triple aarch64-none-linux-gnu -target-feature +sve -fsyntax-only` with target registration requirement.
- Visible rules being locked in:
  - Vector-by-vector shifts across SVE types are rejected as invalid binary expressions.
  - Floating operands on either side produce “used type ... where integer is required”.
  - `svbool_t` is invalid in shift expressions.
  - Scalar FP literals (`0.f`, `0.`) are explicitly rejected as shift operands too.
- Integration role: regression protection around Clang’s integer-required checks and SVE vector operator exclusions.
- Risks/study notes:
  - This file is extremely repetitive but valuable because it distinguishes two diagnostic classes: generic invalid-expression rejection versus “integer required”.
  - There are no positive cases, so the file documents forbidden combinations rather than the allowed shift model.

## `sources/llvm-project/clang/test/Sema/aarch64-sve-vector-subscript-ops.c`

- Purpose: sema checks for SVE vector subscripting, especially index-type validation and `svbool_t` restrictions.
- Important symbols: single `subscript` function using all SVE vector categories.
- Configuration: same AArch64 `+sve` `clang_cc1 -verify` setup as other operator tests.
- Visible rules being locked in:
  - `svbool_t` cannot be subscripted at all, even with integer literal `0`.
  - Other SVE data vectors reject non-integer subscripts (`0.f`, `0.`) with the standard “array subscript is not an integer”.
  - By omission, integer-literal subscripting of non-`svbool_t` vectors is intended to be accepted by sema.
- Integration role: targeted regression test for Clang’s subscript semantics on sizeless SVE vector types.
- Risks/study notes:
  - This is one of the few files where the lack of an expected error on `vec[0]` is itself meaningful.
  - Coverage is intentionally narrow: it checks index typing, not bounds or value semantics.

## `sources/llvm-project/clang/test/Sema/aarch64-sve-vector-trig-ops.c`

- Purpose: negative sema coverage for elementwise trig and hyperbolic builtins with SVE vectors.
- Important symbols: `test_asin_vv_i8mf8`, `test_acos_vv_i8mf8`, `test_atan_vv_i8mf8`, `test_atan2_vv_i8mf8`, `test_sin_vv_i8mf8`, `test_cos_vv_i8mf8`, `test_tan_vv_i8mf8`, `test_sinh_vv_i8mf8`, `test_cosh_vv_i8mf8`, `test_tanh_vv_i8mf8`; all use `svfloat32_t`.
- Configuration: same `clang_cc1 -verify`, AArch64 `+sve`, `-disable-O0-optnone`.
- Visible rule being locked in: these builtins all reject SVE `svfloat32_t` and emit the same first-argument type diagnostic as the exp/log/pow tests.
- Dependencies/integration: binds the SVE frontend behavior consistently across unary and binary math builtins (`atan2` is the only binary case here).
- Risks/study notes:
  - The repeated identical expectation suggests the real value is ensuring broad builtin-family consistency.
  - As in the other builtin files, the function naming scheme does not describe the visible SVE operand type.
