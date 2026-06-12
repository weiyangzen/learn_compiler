# Research: sources/automake/m4/prog-cc-c-o.m4

## Purpose
`prog-cc-c-o.m4` probes whether the C compiler supports `-c` and `-o` together and rewrites `CC` through Automake's `compile` wrapper when it does not.

## Important APIs/Data Structures
- Macros: `_AM_PROG_CC_C_O` and the backward-compatible `AM_PROG_CC_C_O`.
- Cache variable: `am_cv_prog_cc_c_o`.
- Rewritten variable: `CC`, potentially prefixed with `$am_aux_dir/compile`.

## Control Flow
- The main macro requires `AM_AUX_DIR_EXPAND` and the auxiliary `compile` script, pushes the C language, and compiles a test program twice with `-c -o`.
- If either attempt fails or the expected object is absent, the cached result becomes `no`.
- On failure it rewrites `CC` to run through the `compile` helper before the real compiler, then pops the language context.
- The public `AM_PROG_CC_C_O` macro simply ensures `AC_PROG_CC` has run.

## Dependencies
- Depends on `m4/auxdir.m4`, `AM_RUN_LOG`, and the distributed `sources/automake/lib/compile` helper.
- Uses Autoconf's language-testing machinery and external C compilers.
- `m4/init.m4` redefines `AC_PROG_CC` to call this automatically.

## Integration Points
- Ensures generated compile rules remain portable even on compilers with broken `-c -o` support.
- The `compile` helper becomes part of the command line only when needed, minimizing disruption on normal toolchains.
- Installed in the public M4 set and paired with an executable helper distributed in `lib/local.mk`.

## Risks
- Like `AM_PROG_AR`, it rewrites a core tool variable as a workaround, which is intentionally intrusive.
- Compiler wrappers and toolchain launchers may interact poorly with the injected `compile` script if command expectations are unusual.
- The probe must stay aligned with Autoconf's own behavior to avoid contradictory results.

## Test/Build Signals
- Configure logs show the check for whether `$CC` understands `-c` and `-o` together.
- On failing compilers, successful builds via the `compile` wrapper are the crucial signal.
- Cleanup of test artifacts is part of the probe and should leave no residue in the build tree.
