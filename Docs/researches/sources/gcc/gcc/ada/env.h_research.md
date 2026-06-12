# Research: sources/gcc/gcc/ada/env.h

## Purpose
Declares the small C ABI surface for GNAT environment management so other runtime/compiler components can call the portability layer implemented in `env.c`.

## Important APIs/Data Structures
- `extern void __gnat_getenv(char *name, int *len, char **value);`
- `extern void __gnat_setenv(char *name, char *value);`
- `extern char **__gnat_environ(void);`
- `extern void __gnat_unsetenv(char *name);`
- `extern void __gnat_clearenv(void);`
- No data structures are defined here.

## Control Flow
This header has no executable logic. Its main role is to freeze signatures, especially the mixed pointer/out-parameter form of `__gnat_getenv`.

## Dependencies
- Depends on the implementation in `env.c`.
- Consumers depend on C string conventions and raw `char **` environment layout.

## Integration Points
- Shared include point for C or mixed-language code that needs GNAT’s environment helpers.
- Mirrors the API shape exported to Ada-facing runtime code.

## Risks
- Minimal abstraction: callers handle raw pointers, lengths, and environment table mutation semantics themselves.
- Signature drift between `env.h` and `env.c` would break cross-language linkage quickly.

## Test/Build Signals
- Build signal is successful inclusion from consumers and clean linkage against `env.c`.
- Functional validation comes indirectly from environment-manipulation tests of the implementation.
