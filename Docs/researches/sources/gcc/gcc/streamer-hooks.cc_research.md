# Research: sources/gcc/gcc/streamer-hooks.cc

## Purpose
`streamer-hooks.cc` provides the single global instance of GCC's streamer callback table and the initializer that resets it. The file is intentionally small because the real behavior lives in clients that install tree and location streaming hooks.

## Important APIs/Data Structures
- `struct streamer_hooks streamer_hooks` is the global callback table defined here.
- `streamer_hooks_init()` is the only function in the file; it zeroes the global table with `memset`.

## Control Flow
- There is no multi-phase logic. Startup or subsystem reset code calls `streamer_hooks_init`, which clears all hook pointers to `NULL`.
- After initialization, other modules are expected to assign function pointers before generic streaming code calls the hook macros declared in the header.

## Dependencies
- Includes `streamer-hooks.h`, plus the standard GCC configuration/core headers needed for the global definition.
- Relies on C runtime `memset` semantics through `system.h`.

## Integration Points
- The file backs the extern declaration in `streamer-hooks.h`.
- Generic tree/LTO streaming code indirectly depends on this storage because the macros in the header dispatch through the global `streamer_hooks` object.

## Risks
- `streamer_hooks_init` clears all callbacks unconditionally. Any caller that uses streaming before installing required hooks will dereference null function pointers through the macros.
- Because the state is global, accidental reinitialization would discard previously installed hook implementations.

## Test/Build Signals
- The build signal here is mainly link-time: this file satisfies the global `streamer_hooks` definition required by streamers.
- Runtime failures would surface quickly as null callback dereferences if initialization and installation order are wrong.
