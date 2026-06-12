# Research: sources/automake/contrib/multilib/multi.m4

## Purpose
This Autoconf macro adds GCC-style multilib support to a package by introducing `--enable-multilib` handling and wiring generated `Makefile` output through `config-ml.in`.

## Important APIs/data structures
- The sole exported API is `AM_ENABLE_MULTILIB([MAKEFILE], [REL-TO-TOP-SRCDIR])`.
- Key variables are `multilib`, `multi_basedir`, `with_target_subdir`, `with_multisrctop`, `with_multisubdir`, and the adjusted `cross_compiling`.
- `AC_OUTPUT_COMMANDS` is the main hook that injects multilib post-processing when the named makefile is rebuilt.

## Control flow
The macro parses `--enable-multilib`, defaulting to `yes`, computes `multi_basedir` differently for in-tree and out-of-tree builds, marks some multilib configurations as effectively cross-compiling, and registers an `AC_OUTPUT_COMMANDS` block. That block checks whether the relevant `Makefile` was regenerated and, if so, sources `${multi_basedir}/config-ml.in` with the needed environment variables exported.

## Dependencies
- Requires Autoconf and the GCC multilib support file `config-ml.in`.
- Assumes external variables like `with_multisubdir` and `with_target_subdir` are meaningful to the included multilib machinery.

## Integration points
This macro is consumed by example tests such as `contrib/t/help-multilib.sh` and `contrib/t/multilib.sh`. In real projects it plugs into `configure.ac` and causes generated `Makefile`s to be rewritten with multilib recursion support.

## Risks
- The macro depends on side-effectful `AC_OUTPUT_COMMANDS`, which is hard to reason about and sensitive to quoting or variable export mistakes.
- Defaulting `--enable-multilib` to `yes` can surprise package authors who include the macro experimentally.
- Build-tree versus source-tree path calculation is fragile when subdir variables are unexpected.

## Test/build signals
- The macro's direct signals are the presence of `--enable-multilib` in `configure --help`, `multi_basedir` substitution, and `config-ml.in` post-processing of generated `Makefile`s.
