# Research: sources/automake/m4/vala.m4

## Purpose
`vala.m4` detects the Vala compiler, optionally enforces a minimum API version, and provides caller hooks for success or failure.

## Important APIs/Data Structures
- Public macro: `AM_PROG_VALAC([MINIMUM-VERSION], [ACTION-IF-FOUND], [ACTION-IF-NOT-FOUND])`.
- Variable: `VALAC`.
- Internal state includes `am__vala_version` from `valac --api-version`.

## Control Flow
- The macro locates `valac` with `AC_PATH_PROG`, defaulting to the literal string `valac` if not found.
- If a minimum version is requested and a real compiler was found, it compares the required and actual API versions with `AS_VERSION_COMPARE`.
- If the compiler is missing or too old, it either runs the caller's failure action or emits default warnings; otherwise it runs the success action or a no-op.

## Dependencies
- Depends on an external `valac` binary and Autoconf version-compare support.
- Uses no other Automake-specific macros from this subset.
- Installed through `m4/local.mk`.

## Integration Points
- Downstream `configure.ac` files can use it to gate Vala source compilation or feature enablement.
- The chosen `VALAC` variable flows into generated make rules elsewhere in Automake.
- Warning-only default failure behavior makes it suitable for optional Vala support.

## Risks
- Defaulting `VALAC` to the string `valac` when not found is subtle; callers must interpret that convention correctly.
- Version checks rely on `--api-version`, so compiler behavior changes there would matter.
- Optional-language paths are often under-tested relative to core C/C++ support.

## Test/Build Signals
- Configure should report version checks when a minimum is requested.
- Successful Vala compilation is the downstream signal when the compiler is found.
- Absent or old compilers should trigger warnings or caller-defined fallback actions rather than mysterious build failures.
