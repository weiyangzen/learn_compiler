# Research: sources/gcc/gcc/config/i386/rtmintrin.h

## Purpose
This header exposes Restricted Transactional Memory intrinsics for Intel RTM-capable targets. It provides the transaction begin, end, and abort entry points plus abort-status constants.

## Important APIs/Data Structures
The important APIs are `_xbegin`, `_xend`, and `_xabort`. Important constants are `_XBEGIN_STARTED`, `_XABORT_EXPLICIT`, `_XABORT_RETRY`, `_XABORT_CONFLICT`, `_XABORT_CAPACITY`, `_XABORT_DEBUG`, `_XABORT_NESTED`, and `_XABORT_CODE(x)`. There are no custom structs.

## Control Flow
Compile-time control rejects direct inclusion and temporarily enables `rtm` when needed. The runtime-facing control flow is defined by the instruction semantics: `_xbegin` returns either `_XBEGIN_STARTED` or an encoded abort status, `_xend` attempts commit, and `_xabort` forces an explicit abort, using an inline function under `__OPTIMIZE__` and a macro otherwise.

## Dependencies
It depends on `_X86GPRINTRIN_H_INCLUDED`, on the `__RTM__` and `__OPTIMIZE__` macros, and on backend builtins `__builtin_ia32_xbegin`, `__builtin_ia32_xend`, and `__builtin_ia32_xabort`.

## Integration Points
This file is included directly by `immintrin.h`, making RTM part of GCC's public x86 intrinsic umbrella. It also depends on backend support for transactional-memory builtins and code generation.

## Risks
The status-bit constants are part of the user-visible contract, so even small changes would break source compatibility. The `_xabort` optimized-versus-macro split is also important because the operand must remain suitable for the underlying instruction constraints.

## Test/Build Signals
Compile tests should verify inclusion, constant visibility, and `_xabort` behavior in optimized and non-optimized builds. Runtime tests on RTM-capable hardware are needed to validate begin/abort/commit status handling.
