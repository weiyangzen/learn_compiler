# Research: sources/gcc/gcc/m2/pge-boot/GSysExceptions.cc

## Purpose
This file connects low-level host signals to Modula-2 exception handlers. It is the runtime bridge for mapping faults like `SIGSEGV`, `SIGBUS`, and `SIGFPE` into gm2 exception callbacks.

## Important APIs/Data Structures
The main export is `SysExceptions_InitExceptionHandlers`, which accepts fifteen procedure wrappers for specific exception categories. Internally the module stores those callbacks in static globals and installs `sigaction` handlers for `SIGBUS`, `SIGSEGV`, and `SIGFPE`.

## Control Flow
Initialization records the callback pointers and then registers dispatcher functions when `HAVE_SIGNAL_H` is available. `sigbusDespatcher` routes `SIGBUS` and `SIGSEGV` to `invalidlocProc`, while `sigfpeDespatcher` inspects `info->si_code` and conditionally calls division, overflow, real-value, or index handlers; without signal support, initialization becomes a no-op.

## Dependencies
The file includes `config.h`, `system.h`, and `gm2-libs-host.h`, with optional use of `GSysExceptions.h` under `MC_M2`. Runtime behavior depends on `sigaction`, `sigemptyset`, `perror`, and signal constants from the host environment.

## Integration Points
This module is the system-facing implementation behind the `SysExceptions` header. Other runtime layers can install language-level exception callbacks once, then rely on the OS signal bridge to invoke them.

## Risks
The `SIGFPE` dispatcher uses bitwise `|` in its `si_code` tests rather than equality or bitwise-and checks, which strongly suggests incorrect dispatch behavior. Range, assignment-range, and several other stored handlers are recorded but never triggered in the shown logic, so declared exception coverage exceeds actual implemented routing in this subset.

## Test/Build Signals
Signal-path testing is essential and should include divide-by-zero and invalid-memory cases on supported hosts. Preprocessor coverage also matters because the file compiles to a stub when signal support is absent.
