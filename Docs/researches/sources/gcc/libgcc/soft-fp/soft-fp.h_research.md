# Research: sources/gcc/libgcc/soft-fp/soft-fp.h

## Purpose
Acts as the top-level configuration and plumbing header for soft-fp. It imports target machine policy, defines default rounding and exception behavior, introduces classification constants and helper typedefs, and then includes the lower operation backends plus the common semantic layer.

## Important APIs/data structures
Important interfaces include `FP_DECL_EX`, `FP_INIT_ROUNDMODE`, `FP_INIT_EXCEPTIONS`, `FP_HANDLE_EXCEPTIONS`, `FP_SET_EXCEPTION`, `FP_CUR_EXCEPTIONS`, the work-bit constants `_FP_WORK_LSB/_ROUND/_GUARD/_STICKY`, the rounding-mode constants `FP_RND_*`, the class constants `FP_CLS_NORMAL/ZERO/INF/NAN`, and the imported operation headers `op-1.h`, `op-2.h`, `op-4.h`, `op-8.h`, and `op-common.h`.

## Control flow
Most of the header is preprocessor selection rather than runtime flow. It chooses the right `sfp-machine.h` variant, supplies defaults for exceptions and rounding hooks when the target does not override them, optionally disables exception machinery under `FP_NO_EXCEPTIONS`, defines classification constants, and then assembles the macro stack by including the word-operation and common-operation headers in a fixed order.

## Dependencies
Depends on target machine policy from `sfp-machine.h` or its libc/kernel variants and, when needed, on `endian.h` and `longlong.h`. Everything else in the listed soft-fp subset depends on this header, either directly from `.c` wrappers or indirectly through format front-ends like `single.h` and `quad.h`.

## Integration points
Every soft-fp source file in this work item includes `soft-fp.h`. It is the only listed location where the class tags, work bits, exception conventions, helper integer typedefs, and included backend headers are assembled into one contract.

## Risks
Portability risk is concentrated here. If the target fails to define byte order, the build stops; if the target defines inconsistent exception, NaN, or word-size policy, the rest of soft-fp can compile while silently behaving incorrectly. Because this header sets defaults, missing target overrides can also fail softly instead of loudly.

## Test/build signals
There are several explicit build-time signals: compile errors for undefined endianness, `_FP_STATIC_ASSERT` support for older compilers, and host-word-size-dependent typedef choices. The inclusion order of `op-1.h` through `op-common.h` is itself a contract that downstream headers depend on.
