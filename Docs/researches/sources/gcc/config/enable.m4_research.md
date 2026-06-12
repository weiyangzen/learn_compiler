# Research: sources/gcc/config/enable.m4

## Purpose
`enable.m4` supplies GCC's reusable macro for declaring and validating `--enable-*` configure options.

## Important APIs/data structures
The main macro is `GCC_ENABLE(FEATURE, DEFAULT, HELP-ARG, HELP-STRING, [validator-or-shell])`. It constructs helper M4 names `_g_switch` and `_g_help`, and writes the normalized shell variable `enable_<feature>`.

## Control flow
The macro expands into `AC_ARG_ENABLE`. Depending on the fifth argument, it either validates the option against a `permit ...` list, enforces plain `yes|no`, or executes caller-provided shell validation logic. If the user did not pass an explicit option, the default value becomes `enable_<feature>`.

## Dependencies
It depends on Autoconf and M4 pattern helpers such as `m4_bmatch` and `m4_bpatsubst`.

## Integration points
Many other GCC macros, including `GCC_CET_FLAGS` and `GCC_LINUX_FUTEX`, build their option parsing on top of this helper.

## Risks
Because it generates shell variable names and validation code indirectly, small mistakes in arguments can produce confusing configure-time behavior. The macro also preserves GCC's older `AC_HELP_STRING` style.

## Test/build signals
Signals include well-formed `configure --help` entries, accepted `--enable-*` values, and early configure errors for invalid option arguments.
