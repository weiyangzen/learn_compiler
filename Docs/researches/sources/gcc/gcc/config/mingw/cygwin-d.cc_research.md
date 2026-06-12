# Research: sources/gcc/gcc/config/mingw/cygwin-d.cc

## Purpose
This file provides Cygwin-specific D frontend target hooks. It teaches the D frontend which builtin version identifiers to expose and how to answer `__traits(getTargetInfo, "objectFormat")`.

## Important APIs/Data Structures
- `cygwin_d_os_builtins()` registers D builtin versions: `Windows`, `Cygwin`, `Posix`, and `CRuntime_Newlib`.
- `cygwin_d_handle_target_object_format()` returns the string literal `"coff"`.
- `cygwin_d_register_target_info()` installs a `d_target_info_spec` table for the `objectFormat` query.
- The file overrides `TARGET_D_OS_VERSIONS`, `TARGET_D_REGISTER_OS_TARGET_INFO`, and `TARGET_D_TEMPLATES_ALWAYS_COMDAT`.
- `targetdm` is instantiated with `TARGETDM_INITIALIZER`.

## Control Flow
When the D frontend initializes target hooks, it uses the overridden macros from this file. That leads to builtin-version registration, target-info handler registration, and COMDAT behavior selection for templates on Cygwin.

## Dependencies
- Includes D frontend target hook headers `tm_d.h`, `d/d-target.h`, and `d/d-target-def.h`.
- Uses GCC tree helpers through `build_string_literal`.

## Integration Points
- Integrates with the D frontend's version system via `d_add_builtin_version`.
- Integrates with D target-info queries via `d_add_target_info_handlers`.
- Exposes COFF object-format knowledge to D language features rather than to the generic backend.

## Risks
- The file hardcodes `"coff"` and a specific runtime model; if Cygwin D semantics change, this hook must stay in sync.
- It is frontend-specific, so backend-side target changes can be missed if corresponding D hooks are not updated.

## Test/Build Signals
Relevant signals are D frontend builds for Cygwin, tests that inspect builtin versions, and D tests covering `__traits(getTargetInfo, "objectFormat")` and template COMDAT behavior.
