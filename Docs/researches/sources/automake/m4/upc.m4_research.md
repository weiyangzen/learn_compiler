# Research: sources/automake/m4/upc.m4

## Purpose
`upc.m4` locates a Unified Parallel C compiler and optionally enables dependency tracking for UPC sources in Automake-generated builds.

## Important APIs/Data Structures
- Public macro: `AM_PROG_UPC`.
- Variables: `UPC` and `UPCFLAGS`.
- Dependency hook: `_AM_DEPENDENCIES([UPC])`.

## Control Flow
- The macro requires `AC_PROG_CC` to ensure object/executable extension knowledge is available.
- It exposes `UPC` and `UPCFLAGS` as overridable variables, searches candidate compiler names (`upcc upc` by default or user-supplied alternatives), and errors out with status 77 if none are found.
- If dependencies are enabled, it hooks the chosen UPC compiler into Automake's dependency-style probing.

## Dependencies
- Depends on `AC_PROG_CC`, `AC_CHECK_TOOLS`, `m4/options.m4`, and `m4/depend.m4`.
- Requires an external UPC compiler.
- Installed as part of the public macro set via `m4/local.mk`.

## Integration Points
- Used by projects with UPC sources so generated makefiles know which compiler and flags to use.
- Shares the same dependency-tracking infrastructure as C, GCJ, and assembler support.
- Its status-77 error convention aligns with "feature missing" configure semantics.

## Risks
- UPC toolchains are niche, so portability regressions may be hard to catch.
- The macro hard-errors when no compiler exists, so projects should gate usage carefully if UPC support is optional.
- Dependency tracking adds another layer of compiler-specific complexity.

## Test/Build Signals
- Configure output should find a UPC compiler or fail explicitly.
- Successful compilation of UPC sources through Automake rules is the downstream signal.
- If enabled, configure should also determine a valid dependency mode for the UPC compiler.
