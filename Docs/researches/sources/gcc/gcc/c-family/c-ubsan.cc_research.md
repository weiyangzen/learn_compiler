# Research: sources/gcc/gcc/c-family/c-ubsan.cc

## Purpose
This file implements C-family front-end instrumentation for UndefinedBehaviorSanitizer. It rewrites GCC trees into conditional sanitizer checks for arithmetic UB, VLA bounds, array bounds, null/alignment checks on references, and member-call receiver validation.

## Important APIs/Data Structures
- Exported instrumentation entry points:
  - `ubsan_instrument_division`
  - `ubsan_instrument_shift`
  - `ubsan_instrument_vla`
  - `ubsan_instrument_return`
  - `ubsan_instrument_bounds`
  - `ubsan_instrument_bounds_pointer_address`
  - `ubsan_array_ref_instrumented_p`
  - `ubsan_maybe_instrument_array_ref`
  - `ubsan_maybe_instrument_reference`
  - `ubsan_maybe_instrument_member_call`
- Important helpers:
  - `get_bound_from_access_with_size`
  - `get_factors_from_mul_expr`
  - `get_index_from_offset`
  - `get_index_from_pointer_addr_expr`
  - `is_instrumentable_pointer_array_address`
  - `ubsan_maybe_instrument_reference_or_call`
- Local data structure:
  - `factor_t { tree factor; tree parent; int pos; }` for decomposing multiplicative offset expressions.

## Control Flow
- Arithmetic instrumentation builds boolean guard expressions with `fold_build*`, then lowers them to `COND_EXPR` trees that either call trap builtins or UBSan handler builtins.
- `ubsan_instrument_division` combines divide-by-zero and signed `INT_MIN / -1` overflow checks when recovery/trap modes allow them to share control flow.
- `ubsan_instrument_shift` separately models exponent-range violations and signed-left-shift base violations, with different behavior across C99, pre-C++20, and newer C++ rules.
- `ubsan_instrument_bounds` handles array-ref bounds, including zero-length arrays, flexible array member exceptions, and `.ACCESS_WITH_SIZE`-derived bounds.
- Pointer-address bounds support reconstructs an index expression from `POINTER_PLUS_EXPR` offset math so the same bounds builtin can be attached.
- Reference/member-call instrumentation checks sanitize flags, alignment requirements, and potential nullness, then wraps the original pointer expression in a side-effecting `COMPOUND_EXPR`.

## Dependencies
- Front-end/common services: `c-family/c-common.h`, `langhooks.h`
- Sanitizer core APIs: `ubsan.h`, `asan.h`
- Tree building and folding helpers from GCC middle-end headers
- Builtin declarations from `builtins.h`
- Layout/alignment helpers from `stor-layout.h`

## Integration Points
- Used by C-family expression conversion and semantic analysis paths that want front-end-level UB checks before gimplification.
- The generated internal calls such as `IFN_UBSAN_BOUNDS` are meant for later compiler passes like `sanopt`.
- `c-convert.cc` integrates with this file for float-cast checking.
- Array/reference instrumentation depends on `current_function_decl` and active sanitizer flags, so it is tied to function-body processing.

## Risks
- The file is highly sensitive to GCC tree shape conventions; small IR changes can invalidate pattern-matching helpers.
- Behavior varies by sanitizer mode bits, trap/recover configuration, language dialect, and target integer mode limits.
- `.ACCESS_WITH_SIZE` and `_BitInt` handling include workaround logic, which suggests portability and library-support edge cases.
- Duplicate instrumentation must be avoided; the file explicitly checks for already-instrumented array refs.

## Test/Build Signals
- Build signal is successful compilation against sanitizer, builtin, and tree APIs.
- Functional signals come from `-fsanitize=` test coverage for divide, shift, VLA, bounds, null, alignment, and member-call cases.
- Dialect-sensitive behavior should be validated across C, C++11/14/17, and C++20+ because the shift rules differ in-file.
