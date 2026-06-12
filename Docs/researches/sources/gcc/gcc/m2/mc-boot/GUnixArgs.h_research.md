# Research: sources/gcc/gcc/m2/mc-boot/GUnixArgs.h

## Purpose
This header declares the GNU Modula-2 runtime interface for accessing process startup arguments and environment vectors. It is the ABI boundary for retrieving `argc`, `argv`, and `envp` from runtime-managed storage.

## Important APIs/Data Structures
The API is intentionally small: `UnixArgs_GetArgC(void)` returns the argument count, `UnixArgs_GetArgV(void)` returns a raw pointer to the argument vector, and `UnixArgs_GetEnvV(void)` returns a raw pointer to the environment vector. No structs or opaque handles are defined here.

## Control Flow
There is no implementation in the allowed file set, so only the intended call flow is visible: read `argc` first if bounds matter, then fetch `argv` or `envp` pointers and cast them at the consumer boundary. The `_UnixArgs_C` macro switches `EXTERN` mode between declaration and definition builds.

## Dependencies
The header includes `GSYSTEM.h` plus the standard generated preamble from `config.h`, `system.h`, and `<stdbool.h>`. The raw-pointer returns avoid any dependency on higher-level string or container headers.

## Integration Points
This file likely sits near the process bootstrap path for runtime initialization, where startup vectors are captured and later exposed to compiled Modula-2 code. Its use of `void *` rather than `char **` suggests it is designed to preserve language neutrality at the ABI level and let callers cast as needed.

## Risks
Because only declarations are visible, ownership, lifetime, encoding, and mutability of the returned vectors are unspecified. The `void *` return type removes compile-time type safety and can hide platform-specific layout issues. Without the implementation, it is also unclear whether the values are direct process pointers or copies stored by the runtime.

## Test/Build Signals
The auto-generated header banner points back to `UnixArgs.def`. The absence of inline helpers or macros means any validation has to happen in the unseen implementation or in runtime integration tests that verify startup argument propagation.
