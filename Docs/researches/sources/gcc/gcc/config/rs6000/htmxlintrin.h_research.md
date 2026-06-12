# Research: sources/gcc/gcc/config/rs6000/htmxlintrin.h

## Purpose
This header implements the XL-compiler-compatible RS/6000 execution intrinsics for Hardware Transactional Memory. It provides inline wrappers for beginning, ending, suspending, aborting, and diagnosing transactions, layered on top of GCC HTM builtins and the status macros from `htmintrin.h`.

## Important APIs/Data Structures
- Compile guards require `__HTM__`, and the header includes both `<stdint.h>` and `<htmintrin.h>`.
- Buffer-layout macros `_TEXASR_PTR`, `_TEXASRU_PTR`, `_TEXASRL_PTR`, and `_TFIAR_PTR` define how a `TM_buff_type` transaction buffer stores failure metadata.
- `typedef char TM_buff_type[16];` fixes the ABI-visible scratch-buffer size and layout.
- Transaction-control intrinsics include `__TM_simple_begin`, `__TM_begin`, `__TM_end`, `__TM_abort`, `__TM_named_abort`, `__TM_resume`, and `__TM_suspend`.
- Diagnostic helpers include `__TM_is_user_abort`, `__TM_is_named_user_abort`, `__TM_is_illegal`, `__TM_is_footprint_exceeded`, `__TM_nesting_depth`, `__TM_is_nested_too_deep`, `__TM_is_conflict`, `__TM_is_failure_persistent`, `__TM_failure_address`, and `__TM_failure_code`.
- `_HTM_TBEGIN_STARTED` provides the success sentinel compatible with other transactional APIs such as s390's.

## Control Flow
`__TM_simple_begin` and `__TM_begin` call `__builtin_tbegin(0)` and return `_HTM_TBEGIN_STARTED` on success. On failure, `__TM_begin` snapshots TEXASR/TEXASRU and TFIAR into the caller-supplied 16-byte buffer, with a 64-bit versus 32-bit branch controlling how the TEXASR halves are stored. `__TM_end` calls `__builtin_tend(0)`, decodes the returned CR0 state with `_HTM_STATE`, and reports success only if execution remains transactional. Query helpers mostly read fields back from the saved buffer, except `__TM_nesting_depth`, which branches between the live `__builtin_ttest()`/`__builtin_get_texasr()` state and the saved failure record depending on whether the caller is still in a transaction.

## Dependencies
- Requires RS/6000 HTM builtins such as `__builtin_tbegin`, `__builtin_tend`, `__builtin_tabort`, `__builtin_tresume`, `__builtin_tsuspend`, `__builtin_ttest`, `__builtin_get_texasr`, `__builtin_get_texasru`, and `__builtin_get_tfiar`.
- Relies on the bit-decoding types and macros from `htmintrin.h`.
- Uses GCC inline-function attributes `__gnu_inline__`, `__always_inline__`, and `__artificial__`.

## Integration Points
- Presents the higher-level user-facing HTM API for code that expects XL-style transactional intrinsics on Power.
- Bridges raw GCC builtins to an ABI-stable failure-buffer contract that callers can inspect after aborted transactions.
- Can be included from C and C++ code; the `extern "C"` block stabilizes linkage in C++ builds.

## Risks
- The 16-byte buffer layout is ABI-sensitive; any change would break callers that persist or interpret transaction records.
- `__TM_begin` writes different subsets of TEXASR state on 32-bit and 64-bit builds, so consumers must understand the split representation.
- Helper functions assume the caller passed a valid, properly sized buffer and do not perform bounds or null checks.
- Success detection in `__TM_end` depends on the architectural CR0 state returned by `tend`; backend builtin changes here would alter semantics.

## Test/Build Signals
- Compile tests should verify that the header is only usable when HTM is enabled and that both C and C++ inclusion succeed.
- Runtime HTM tests that force user aborts, conflicts, footprint overflows, and nesting failures provide the strongest signal that buffer capture and decoding are correct.
- 32-bit and 64-bit target runs are both important because `__TM_begin` stores failure metadata differently across the two modes.
