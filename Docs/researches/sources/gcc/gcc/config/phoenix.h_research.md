# Research: sources/gcc/gcc/config/phoenix.h

## Purpose
This is the common OS-layer configuration for Phoenix-RTOS targets. It injects preprocessor builtins, defines the default C library linkage behavior, and adjusts stdint selection for 32-bit integer typedefs.

## Important APIs/Data Structures
- `TARGET_OS_CPP_BUILTINS()`: defines `phoenix`, `unix`, and matching builtin asserts.
- `STD_LIB_SPEC`: selects `-lg` for debug builds and chooses profiled vs normal libc for non-shared links.
- `STDINT_LONG32 = 0`: forces stdint selection toward `unsigned int` rather than `unsigned long int` for 32-bit types.

## Control Flow
- Front-end preprocessing invokes `TARGET_OS_CPP_BUILTINS`.
- Driver link-spec logic uses `STD_LIB_SPEC` when constructing the final link line.
- Stdint header generation/selection uses `STDINT_LONG32` as a compile-time policy input.

## Dependencies
- Depends on GCC generic OS-target hooks and the `stdint-newlib.h` logic mentioned in the comment.

## Integration Points
- Shared by any Phoenix-RTOS target backend.
- Visible to both preprocessing and driver/link stages.

## Risks
- Small file, but builtin names and stdint policy are externally visible to user code.
- `STD_LIB_SPEC` must stay consistent with the Phoenix runtime library packaging model.

## Test/Build Signals
- Preprocessor builtin tests and simple link-driver spec tests are the direct signals.
- Stdint conformance checks on Phoenix targets validate the `STDINT_LONG32` override.
