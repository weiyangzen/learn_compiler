# Research: sources/gcc/gcc/config/i386/rdos.h

## Purpose
This header supplies RDOS-specific target settings for the i386 backend. It sets executable naming, TLS segment defaults, a target-identification macro, and RDOS preprocessor builtins.

## Important APIs/Data Structures
The important interfaces are `TARGET_EXECUTABLE_SUFFIX`, `TARGET_TLS_DIRECT_SEG_REFS_DEFAULT`, `DEFAULT_TLS_SEG_REG`, `TARGET_RDOS`, and `TARGET_OS_CPP_BUILTINS`. The file is macro-only and does not introduce new data structures.

## Control Flow
All control flow is compile-time. GCC consults the executable suffix during driver/output decisions, uses the TLS defaults during address-space and thread-local lowering, and expands `TARGET_OS_CPP_BUILTINS` to inject `__RDOS__` plus a `system=rdos` assertion.

## Dependencies
It depends on the base i386 target configuration for symbols like `MASK_TLS_DIRECT_SEG_REFS` and `ADDR_SPACE_SEG_GS`. It also assumes the broader target machinery will consume `TARGET_RDOS` to recognize the OS variant.

## Integration Points
This file is the RDOS overlay on top of the generic x86 target. It ties together preprocessor identity, thread-local storage defaults, and output naming for RDOS builds.

## Risks
TLS defaults are ABI-sensitive, so changing the segment register or direct-reference policy would affect generated code broadly. Even the `.exe` suffix matters because it controls the default output naming contract for the platform.

## Test/Build Signals
Signals include preprocessing tests that inspect `__RDOS__`, target-macro checks for `TARGET_RDOS`, and compile or link tests that validate TLS addressing choices and the emitted executable suffix.
