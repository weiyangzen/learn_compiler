# Research: sources/flex/m4/ax_prog_cc_for_build.m4

## Purpose
This vendored Autoconf Archive macro discovers a compiler that produces executables for the build machine rather than the host machine. Flex uses it to support bootstrap generation, especially during cross-compilation.

## Important APIs/data structures
- Defines `AX_PROG_CC_FOR_BUILD`.
- Produces substituted variables such as `CC_FOR_BUILD`, `CPP_FOR_BUILD`, `BUILD_EXEEXT`, `BUILD_OBJEXT`, and `GCC_FOR_BUILD`.
- Temporarily remaps many Autoconf cache and tool variables with `pushdef`/`popdef`.

## Control flow
- Requires standard compiler/canonical-build macros first.
- Renames Autoconf internals so normal compiler detection runs against the build machine namespace.
- Executes compiler and preprocessor discovery for the build platform.
- Restores the host-side variables and substitutes the build-side results into generated Makefiles.

## Dependencies
- Depends on Autoconf M4 machinery and canonical build detection.

## Integration points
- Called from `configure.ac`.
- Consumed by `src/Makefile.am` for cross-bootstrap of `stage1flex`.

## Risks
- Macro complexity is high; stale versions can break newer cross-build expectations.
- It depends on subtle Autoconf internals and cached-variable naming conventions.

## Test/build signals
- The explicit serial number and detailed variable remapping show this is a maintained portability workaround, not a project-local one-off.
