# Research: sources/automake/m4/ar-lib.m4

## Purpose
`ar-lib.m4` detects the host archiver interface and rewrites `AR` through Automake's `ar-lib` wrapper when Microsoft-style `lib` semantics are needed.

## Important APIs/Data Structures
- Public macro: `AM_PROG_AR([ACT-IF-FAIL])`.
- Cache variable: `am_cv_ar_interface`.
- Substituted variables: `AR` and the default `ARFLAGS=cr`.

## Control Flow
- The macro enforces ordering before libtool-related macros, requires `AM_AUX_DIR_EXPAND`, and requires the auxiliary file `ar-lib`.
- It discovers a candidate archiver with `AC_CHECK_TOOLS`, compiles a test object, and tries first GNU/Unix `ar` syntax, then Microsoft `lib` syntax.
- The resulting interface dispatch either leaves `AR` alone, rewrites it as `"$am_aux_dir/ar-lib $AR"`, or errors out via `ACT-IF-FAIL`/`AC_MSG_ERROR`.

## Dependencies
- Depends on `AM_AUX_DIR_EXPAND` and the `ar-lib` helper script.
- Uses Autoconf compiler-test machinery and external archivers `ar`, `lib`, or `link -lib`.
- Interacts with C language setup via `AC_LANG_PUSH([C])`.

## Integration Points
- Intended for configure scripts that need archiver portability before generated make rules use `AR`.
- Uses the auxiliary directory machinery from `m4/auxdir.m4`.
- Complements `sources/automake/lib/ar-lib`, which is the runtime wrapper it may inject.

## Risks
- Rewriting `AR` is called out in comments as a workaround, so the macro is knowingly invasive.
- Nonstandard or wrapper archivers may fail detection and trip configure-time errors.
- Ordering relative to libtool macros matters and can cause subtle integration failures if changed.

## Test/Build Signals
- Configure logs show the cache check for "the archiver interface".
- Successful builds on Microsoft-style toolchains require `AR` to be rewritten through `ar-lib`.
- Failure is explicit via `AC_MSG_ERROR` when the interface cannot be determined.
