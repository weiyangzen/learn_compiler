# Research: sources/gcc/gcc/config/s390/htmxlintrin.h

## Purpose
`htmxlintrin.h` provides IBM XL-compiler-compatible transactional-memory intrinsics for S/390 on top of GCC builtins. It wraps GCC HTM builtins with names and behaviors expected by XL-compatible source code.

## Important APIs/Data Structures
- Includes:
  - `<stdint.h>`
  - `<htmintrin.h>` for `struct __htm_tdb` and HTM constants.
- Entry points:
  - `__TM_simple_begin()`
  - `__TM_begin(void* const tdb)`
  - `__TM_end()`
  - `__TM_abort()`
  - `__TM_named_abort(unsigned char const code)`
  - `__TM_non_transactional_store(void* const addr, long long const value)`
  - `__TM_nesting_depth(void* const tdb_ptr)`
  - diagnostic predicates such as `__TM_is_user_abort`, `__TM_is_named_user_abort`, `__TM_is_illegal`, `__TM_is_footprint_exceeded`, `__TM_is_nested_too_deep`, `__TM_is_conflict`, `__TM_is_failure_persistent`
  - accessors `__TM_failure_address` and `__TM_failure_code`
- Underlying compiler builtins:
  - `__builtin_tbegin_nofloat`, `__builtin_tend`, `__builtin_tabort`, `__builtin_non_tx_store`, `__builtin_tx_nesting_depth`

## Control Flow
- `__TM_simple_begin` and `__TM_begin` both start a transaction through `__builtin_tbegin_nofloat`, with or without a transaction-diagnostic block pointer.
- `__TM_end` commits via `__builtin_tend`.
- `__TM_abort` and `__TM_named_abort` synthesize abort codes using `_HTM_FIRST_USER_ABORT_CODE`.
- `__TM_non_transactional_store` performs a non-transactional store by casting the address to `uint64_t*` and calling the GCC builtin.
- `__TM_nesting_depth` first asks the runtime builtin for current nesting depth; if that reports zero, it falls back to the diagnostic block’s saved `nesting_depth` when `format == 1`.
- Diagnostic helpers uniformly cast `tdb_ptr` to `struct __htm_tdb*`, check `format == 1`, and then inspect `abort_code` or related fields.
- `__TM_failure_address` returns `atia` directly on `__s390x__` and truncates to 32 bits on 31-bit builds.

## Dependencies
- Requires GCC support for the S/390 transactional-memory builtins.
- Depends on `htmintrin.h` for layout and constants.
- Uses GNU inline attributes heavily; the comment notes an inlining limitation for the begin wrappers because the builtins are treated as `returns_twice`.
- Exposes `extern "C"` guards for C++ interoperability.

## Integration Points
- Lets XL-oriented user code compile on GCC without renaming transactional APIs.
- Couples directly to GCC builtin semantics and the diagnostic-block layout from `htmintrin.h`.
- The failure and classification helpers encode policy decisions about which `abort_code` values map to illegal instructions, footprint overflow, conflicts, and persistent failure.

## Risks
- The compatibility layer assumes specific builtin semantics and diagnostic encodings; any backend change in abort-code meaning would require synchronized updates here.
- The begin wrappers are intentionally not forced inline due to the `returns_twice`/`setjmp` interaction mentioned in the comment; that is a known maintenance edge.
- `__TM_non_transactional_store` assumes a 64-bit store width through `uint64_t`, which is architecture-specific behavior the backend must continue to support.
- Diagnostic helpers trust the caller’s `tdb_ptr`; invalid or uninitialized blocks can yield misleading results.

## Test/Build Signals
- Expected validation includes:
  - compile tests for both C and C++,
  - 31-bit and 64-bit builds to check `__TM_failure_address`,
  - execution or assembly tests proving the wrappers map to the intended builtins,
  - diagnostics tests for representative `abort_code` values and `format != 1`.
- The header is largely inline, so signature or builtin availability errors should surface at compile time quickly.

