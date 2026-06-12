# Research: sources/gcc/gcc/config/gnu-d.cc

## Purpose
This file provides GNU/Hurd-specific D front-end target hooks, defining builtin OS version identifiers and target-info responses for GNU targets.

## Important APIs/Data Structures
- `gnu_d_os_builtins()`: adds D version identifiers `Posix`, `Hurd`, and `CRuntime_Glibc`.
- `gnu_d_handle_target_object_format()`: returns a D tree string literal for `"elf"`.
- `gnu_d_register_target_info()`: registers a handler table mapping `objectFormat` to the object-format callback.
- Hook table export: `struct gcc_targetdm targetdm = TARGETDM_INITIALIZER;`

## Control Flow
- During D front-end initialization, `TARGET_D_OS_VERSIONS` invokes `gnu_d_os_builtins()`, which pushes the target version identifiers into the D frontend.
- `TARGET_D_REGISTER_OS_TARGET_INFO` invokes `gnu_d_register_target_info()`, which installs the `objectFormat` query handler.
- Later, a D expression like `__traits(getTargetInfo, "objectFormat")` routes through the registered callback and receives the string literal `elf`.

## Dependencies
- Includes `tm.h`, `tm_d.h`, `d/d-target.h`, and `d/d-target-def.h`.
- Uses D front-end helper APIs such as `d_add_builtin_version`, `d_add_target_info_handlers`, and GCC tree-building API `build_string_literal`.

## Integration Points
- Integrates only with the D front end; it is separate from the C-family GNU target hook setup.
- Aligns the D frontend's view of GNU targets with the broader GCC configuration by marking the object format as ELF and the runtime as glibc-based.

## Risks
- Hardcoded `Hurd` and `CRuntime_Glibc` identifiers assume this file is only selected for the right GNU targets.
- If D frontend handler interfaces change, this file would break at compile time because it directly instantiates the handler table.

## Test/Build Signals
- D front-end tests for `version (Posix)`, `version (Hurd)`, `version (CRuntime_Glibc)`, and `__traits(getTargetInfo, "objectFormat")` are the practical signals.
- Hook-table or tree API changes would cause straightforward compile failures.
