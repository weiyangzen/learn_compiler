# Research: sources/gcc/fixincludes/tests/base/rpc/xdr.h

## Purpose
This file is an expected-output fixture for GCC `fixincludes`. It records how `xdr.h` should look after auto-editing the original vendor-oriented header `fixinc/tests/inc/rpc/xdr.h` when the relevant repair checks are enabled.

## Important APIs/Data Structures
- Macros: `IXDR_GET_LONG`, `IXDR_PUT_LONG`
- Declarations: `xdrstdio_create`
- Types/data: `struct __file_s;`

## Control Flow
- The file is almost entirely preprocessor-driven. Independent `#if defined(...)` regions gate each repaired fragment, so the effective surface depends on which `fixincludes` test macro is injected by the harness.
- Beyond the repair checks, there are few internal decision points; most content is emitted linearly once its block is selected.

## Dependencies
- The semantic source of truth is the original fixture `fixinc/tests/inc/rpc/xdr.h` plus the `fixincludes` rule that rewrites it.

## Integration Points
- This file integrates with GCC's `fixincludes` regression suite rather than normal application code. The suite compares the transformed baseline against what the header-fix logic emits for the corresponding source fixture.
- The named checks map this file to specific platform/header repair families: `RPC_XDR_LVALUE_CAST_A_CHECK`, `RPC_XDR_LVALUE_CAST_B_CHECK`, `STRUCT_FILE_CHECK`.
- Because it mirrors a standard or platform header namespace, failures here can propagate into front-end parsing, libc interop, or system-header compatibility during GCC builds and tests.

## Risks
- The main risk is drift between this expected-output fixture and the real fix rule: if either side changes without the other, `fixincludes` regressions may be masked or reported late.

## Test/Build Signals
- The header advertises itself as auto-edited expected output from `fixinc/tests/inc/rpc/xdr.h`.
- There is no standalone build recipe in this file; the meaningful signal is whether the `fixincludes` tests preprocess or compile the transformed header correctly under the corresponding `*_CHECK` conditions.
- Active checks in this fixture are `RPC_XDR_LVALUE_CAST_A_CHECK`, `RPC_XDR_LVALUE_CAST_B_CHECK`, `STRUCT_FILE_CHECK`.
