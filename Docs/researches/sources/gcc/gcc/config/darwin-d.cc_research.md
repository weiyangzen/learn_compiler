# Research: sources/gcc/gcc/config/darwin-d.cc

## Purpose
Provides Darwin-specific D front-end target hooks. It declares the D language version identifiers for Darwin and exposes target information about the object format and special metadata section names.

## Important APIs/Data Structures
- `darwin_d_os_builtins()`: registers D builtin versions `Posix`, `OSX`, `Apple`, and `darwin`.
- `darwin_d_handle_target_object_format()`: returns `"macho"` as a D target-info string literal.
- `darwin_d_register_target_info()`: installs the `"objectFormat"` handler through `d_target_info_spec`.
- Preprocessor hook overrides: `TARGET_D_OS_VERSIONS`, `TARGET_D_REGISTER_OS_TARGET_INFO`, `TARGET_D_MINFO_SECTION`, `TARGET_D_MINFO_SECTION_START`, `TARGET_D_MINFO_SECTION_END`.
- Exported hook table: `struct gcc_targetdm targetdm = TARGETDM_INITIALIZER;`.

## Control Flow
- On D front-end initialization, GCC picks up the macro-overridden hook functions from this file.
- The OS builtin hook appends a small fixed set of version identifiers.
- The target-info registration hook installs a static handler table terminating with `{ NULL, NULL }`.
- The object-format query path returns a constant tree string node each time it is asked.

## Dependencies
- D front-end support headers `tm_d.h`, `d/d-target.h`, and `d/d-target-def.h`.
- GCC tree helpers such as `build_string_literal`.
- Darwin object format assumptions from the wider target configuration.

## Integration Points
- Consumed by the D front end whenever code uses version conditions like `version(OSX)` or `__traits(getTargetInfo, "objectFormat")`.
- The minfo section-name macros feed D runtime metadata placement on Darwin/Mach-O targets.

## Risks
- The OS version names are hard-coded and intentionally broad; if the D front end later distinguishes more Darwin subplatforms, this file would need expansion.
- The object format is fixed to Mach-O, so this file is only correct for Darwin targets using the expected native binary format.

## Test/Build Signals
- No self-tests are present.
- Successful D front-end compilation on Darwin with correct `version()` resolution and `getTargetInfo("objectFormat") == "macho"` is the key behavioral signal.
