# Research: sources/gcc/gcc/config/moxie/rtems.h

## Purpose
Provides the RTEMS-specific overlay for the Moxie target. Its scope is narrow: declare RTEMS builtins and clear a few base target defaults so RTEMS/common configuration can supply the final values.

## Important APIs/data structures
- `TARGET_OS_CPP_BUILTINS()` defines `moxie`, `__rtems__`, and `system=rtems`.
- `#undef LINK_SPEC`, `SIZE_TYPE`, `PTRDIFF_TYPE`, `WCHAR_TYPE`, and `WCHAR_TYPE_SIZE` deliberately remove base Moxie defaults.

## Control flow
- Preprocessing flow is the main active behavior: every compile gets RTEMS identification macros/assertions from `TARGET_OS_CPP_BUILTINS()`.
- The remaining effect is negative configuration: by undefining link and type macros, later RTEMS/common headers or GCC defaults become authoritative.

## Dependencies
- Depends on inclusion after `moxie.h`, otherwise the `#undef` operations have no practical effect.
- Assumes RTEMS support files elsewhere in GCC provide replacement link specs and type definitions.

## Integration points
- Used when building a Moxie RTEMS target tuple.
- Enables RTEMS-specific conditional compilation in user code via `__rtems__`.
- Hands off final ABI/link configuration to broader RTEMS infrastructure rather than re-declaring it locally.

## Risks
- Because this file mostly removes definitions, include-order mistakes would be hard to diagnose.
- If replacement RTEMS macros are not provided later, the target could fall back to unintended defaults.

## Test/build signals
- Preprocessor tests should confirm `__rtems__` and `system=rtems`.
- Link/build validation should ensure the final target still has coherent startup/link specs after the local `LINK_SPEC` removal.
