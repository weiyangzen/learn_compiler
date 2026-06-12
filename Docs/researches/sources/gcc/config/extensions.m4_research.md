# Research: sources/gcc/config/extensions.m4

## Purpose
`extensions.m4` backports `AC_USE_SYSTEM_EXTENSIONS` for older Autoconf versions so configure scripts can enable nonstandard but necessary libc and OS extensions consistently.

## Important APIs/data structures
It conditionally defines `AC_USE_SYSTEM_EXTENSIONS` when Autoconf is older than 2.62. Important outputs are preprocessor defines like `_ALL_SOURCE`, `_GNU_SOURCE`, `_POSIX_PTHREAD_SEMANTICS`, `_TANDEM_SOURCE`, `__EXTENSIONS__`, and Minix-specific defines.

## Control flow
If the active Autoconf version lacks the built-in macro, this file defines one that checks for Minix, emits `AH_VERBATIM` blocks for extension macros, probes whether defining `__EXTENSIONS__` is safe by compiling a default include set, and then `AC_DEFINE`s the chosen feature-test macros.

## Dependencies
It depends on Autoconf version gating, header checks, and compile tests using the default language/compiler setup.

## Integration points
Configure scripts expand this macro early so later header and function checks run with the desired feature-test environment.

## Risks
Feature-test macros can alter visible APIs and semantics. The file tries to be broad, but platform interactions around `__EXTENSIONS__` and `_GNU_SOURCE` are historically delicate.

## Test/build signals
Signals are generated headers and `config.log` entries showing the extension macros were defined, plus improved success of subsequent header/function probes on strict libc environments.
