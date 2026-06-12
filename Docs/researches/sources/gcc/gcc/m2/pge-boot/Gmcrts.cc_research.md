# Research: sources/gcc/gcc/m2/pge-boot/Gmcrts.cc

## Purpose
This file implements a few runtime fatal exception reporters used by generated Modula-2 code. It handles missing `CASE` selections, falling off a function without return, and a generic `_throw` diagnostic.

## Important APIs/Data Structures
The exported functions are `CaseException`, `ReturnException`, and `_throw`. There is no persistent state or custom data structure.

## Control Flow
Each function writes a diagnostic message to `stderr` and terminates the process with `_exit(1)`. There is no unwinding, recovery, or callback dispatch.

## Dependencies
The file includes `config.h` and `system.h` and relies on `fprintf`, `stderr`, and `_exit`. It is standalone relative to the rest of the gm2 runtime.

## Integration Points
Generated code in modules such as `GStdIO.cc` contains unreachable tails calling `ReturnException`, showing this file is a shared fatal-reporting endpoint for compiler-generated guards. It complements `GSysExceptions` by covering language-level fatal cases rather than OS signals.

## Risks
Using `_exit` bypasses stdio flushing and atexit handlers, which is deliberate but can surprise callers expecting orderly shutdown. Messages are fixed English strings with source file and line number only, so richer runtime context is lost.

## Test/Build Signals
Tests should invoke each function in a subprocess and verify the emitted message and exit code. Linkage is straightforward as long as generated modules keep using these symbol names.
