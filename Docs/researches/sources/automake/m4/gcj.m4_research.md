# Research: sources/automake/m4/gcj.m4

## Purpose
`gcj.m4` locates the GNU Java compiler and initializes flags and dependency tracking for Java compilation in Automake-managed projects.

## Important APIs/Data Structures
- Public macro: `AM_PROG_GCJ`.
- Variables: `GCJ` and `GCJFLAGS`.
- Optional dependency hook: `_AM_DEPENDENCIES(GCJ)` when `no-dependencies` is not set.

## Control Flow
- The macro searches for `gcj` with `AC_CHECK_TOOLS`.
- If none is found it errors immediately.
- It defaults `GCJFLAGS` to `-g -O2` when unset, substitutes the variable, and conditionally enables dependency tracking support.

## Dependencies
- Depends on the external `gcj` tool and on Automake option/dependency macros.
- Uses `AC_CHECK_TOOLS`, `AC_SUBST`, and `_AM_IF_OPTION`.
- Relevant only to projects still using GCJ-based Java workflows.

## Integration Points
- Called from `configure.ac` when Java source support is needed in Automake-generated makefiles.
- Shares dependency infrastructure with C, UPC, and assembler helpers.
- Installed with the rest of Automake's macro library via `m4/local.mk`.

## Risks
- GCJ is obsolete in many environments, so this macro may be lightly exercised and prone to bit rot.
- Hard failure when `gcj` is absent is correct for explicit users but can surprise projects that do not gate calls conditionally.
- Defaulting flags globally may conflict with toolchain-specific tuning.

## Test/Build Signals
- Configure output shows whether `gcj` was found and substitutes `GCJFLAGS`.
- Java builds succeeding through Automake's GCJ rules are the main integration signal.
- Dependency tracking, if enabled, additionally exercises the `_AM_DEPENDENCIES(GCJ)` probe path.
