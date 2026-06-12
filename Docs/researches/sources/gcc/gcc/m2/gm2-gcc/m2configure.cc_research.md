# Research: sources/gcc/gcc/m2/gm2-gcc/m2configure.cc

## Purpose
`m2configure.cc` exposes a small set of configuration-derived values to the GM2 front end, mainly the path to the C preprocessor executable and the target’s `TARGET_IEEEQUAD_DEFAULT` setting.

## Important APIs/Data Structures
- Helper: `gen_gm2_libexec`, which builds `<libexec>/<target-machine>/<target-version>`.
- Exported functions: `m2configure_FullPathCPP` and `m2configure_TargetIEEEQuadDefault`.
- Uses configuration constants such as `STANDARD_LIBEXEC_PREFIX`, `DEFAULT_TARGET_MACHINE`, `DEFAULT_TARGET_VERSION`, and `DIR_SEPARATOR`.

## Control Flow
`m2configure_FullPathCPP` first checks `M2Options_GetCpp()`. If CPP use is disabled it returns `NULL`. If enabled, it consults `M2Options_GetB()` for a `-B` prefix; if absent, it synthesizes a default GM2 libexec path. An empty path means use bare `"cc1"`, otherwise it appends the separator and program name. `m2configure_TargetIEEEQuadDefault` is a compile-time conditional wrapper: return the macro value when defined, otherwise `-1`.

## Dependencies
- Includes `config.h`, `system.h`, `libiberty.h`, `gcc-consolidation.h`, `gm2-lang.h`, `m2-tree.h`, `m2convert.h`, `m2assert.h`, `m2builtins.h`, `m2decl.h`, `m2expr.h`, `m2options.h`, `m2/gm2version.h`, and `m2/gm2config.h`.
- The actual logic depends most directly on `M2Options` and build-time configuration macros.

## Integration Points
- Used by preprocessing and possibly builtin/type-selection code that needs configuration-driven behavior.
- `TargetIEEEQuadDefault` informs long-double and `LONGREAL` decisions elsewhere in the front end.

## Risks
- `FullPathCPP` returns heap-allocated strings in several branches, so ownership must be respected by callers.
- The program name is hard-coded as `"cc1"` despite the comment describing the C preprocessor, which is worth noticing during maintenance.
- Behavior depends on a mix of runtime options and compile-time macros, making environment-specific regressions plausible.

## Test/Build Signals
- Useful tests should cover `-fcpp` on/off behavior, `-B` path handling, empty-path fallback, and targets with or without `TARGET_IEEEQUAD_DEFAULT`.
- Build compatibility depends on configuration headers and `M2Options` APIs remaining stable.
