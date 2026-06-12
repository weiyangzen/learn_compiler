# Research: sources/gcc/gcc/m2/gm2-libs/termios.def

## Purpose
Provides a procedural Modula-2 wrapper around POSIX `termios` state, exposing raw-mode setup, baud-rate control, flush/flow operations, and per-flag/per-control-character access.

## Important APIs/Data Structures
`TERMIOS` is exposed as an opaque `ADDRESS`. Two enums carry most of the semantic surface: `ControlChar` indexes terminal control bytes such as `vintr` and `veof`, and `Flag` enumerates input/output/local mode flags plus baud-rate and character-size settings. Procedures cover allocation/destruction, `cfget*`/`cfset*`, `tcgetattr`/`tcsetattr`, `cfmakeraw`, flush/flow helpers, and `GetFlag`/`SetFlag`/`GetChar`/`SetChar`.

## Control Flow
Expected usage is allocate or reuse a `TERMIOS` object, read current state from a file descriptor, mutate flags/chars or baud rate, and apply the result with `tcsetattr`. The definition module contributes the contract only.

## Dependencies
Depends on a C implementation that understands host `termios` layout and on `SYSTEM.ADDRESS` for the opaque storage pointer.

## Integration Points
This module gives higher-level gm2 code a stable procedural API over otherwise macro-heavy C terminal interfaces. `GSelective.c` is complementary in that it handles readiness and raw byte I/O while `termios.def` handles terminal mode configuration.

## Risks
The `Flag` enum bakes in many platform-specific names and rates; unsupported values must be handled by the implementation, which is why several procedures return `BOOLEAN` support indicators. Because `TERMIOS` is an opaque address, callers must respect implementation allocation and lifetime rules.

## Test/Build Signals
Build success requires the backing wrapper to compile against host `termios`. Runtime validation should cover `cfmakeraw`, baud changes, flag round-trips, and graceful handling of unsupported flags on the current platform.
