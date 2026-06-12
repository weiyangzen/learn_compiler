# Research: sources/automake/m4/strip.m4

## Purpose
`strip.m4` ensures `make install-strip` uses Automake's `install-sh` helper so cross-compilation environments can honor a user-selected `STRIP` program instead of a vendor `install`'s built-in strip behavior.

## Important APIs/Data Structures
- Public macro: `AM_PROG_INSTALL_STRIP`.
- Substituted variable: `INSTALL_STRIP_PROGRAM`.
- It may discover `STRIP` with `AC_CHECK_TOOL`.

## Control Flow
- The macro requires `AM_PROG_INSTALL_SH`.
- If cross-compiling is not definitively `no`, it looks up a host-appropriate `strip` tool.
- It always sets `INSTALL_STRIP_PROGRAM` to `$(install_sh) -c -s` and substitutes it.

## Dependencies
- Depends on `m4/install-sh.m4` and the distributed `sources/automake/lib/install-sh`.
- Uses Autoconf's `AC_CHECK_TOOL`.
- Consumed from `m4/init.m4`.

## Integration Points
- Generated makefiles use `INSTALL_STRIP_PROGRAM` for `make install-strip`.
- The actual stripping semantics rely on `install-sh` honoring `STRIPPROG`.
- This macro is part of Automake's standard initialization sequence.

## Risks
- Cross-compiling support is the primary reason for the macro, so regressions may only show up off the native toolchain.
- Always routing through `install-sh` for strip installs is deliberate; changing that would affect portability.
- The test avoids relying on `cross_compiling=yes` exactly because Autoconf can also set `maybe`, so logic changes must respect that nuance.

## Test/Build Signals
- Configure substitution of `INSTALL_STRIP_PROGRAM` is the immediate signal.
- `make install-strip` using the correct host strip tool in cross builds is the critical integration test.
- Presence of `install-sh` and `STRIP` handling elsewhere completes the workflow.
