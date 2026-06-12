# Research: sources/gcc/gcc/m2/gm2-libs-ch/SysExceptions.c

## Purpose
Connects POSIX signals to Modula-2 runtime exception handler callbacks.

## Important APIs/Data Structures
- Exported functions: sigbusDespatcher, sigfpeDespatcher, SysExceptions_InitExceptionHandlers
- Runtime hooks/registration points: _M2_SysExceptions_init, _M2_SysExceptions_fini
- Direct includes: config.h, system.h, gm2-libs-host.h, GSysExceptions.h

## Control Flow
Initialization stores callback pointers supplied by the runtime, installs `sigaction` handlers for `SIGBUS`, `SIGSEGV`, and `SIGFPE`, and routes signal deliveries into the saved Modula-2 exception procedures. `sigbusDespatcher` maps memory faults to invalid-location exceptions, while `sigfpeDespatcher` inspects `si_code` to choose divide, value, or index handlers.

## Dependencies
Direct textual dependencies come from: config.h, system.h, gm2-libs-host.h, GSysExceptions.h.

## Integration Points
The file lives in `gm2-libs-ch`, the C helper layer that backs higher-level Modula-2 library modules through exported C entry points and registration hooks. Higher-level Modula-2 modules call into these wrappers through generated foreign-function bindings or hand-written definition modules.

## Risks
Signal handlers run under async-signal constraints, yet the implementation delegates immediately through stored procedure pointers. The `si_code` tests use bitwise `|` rather than equality/bitwise-and style checks, which is worth scrutiny if behavior looks too broad.

## Test/Build Signals
Build signals include successful compilation of the wrapper plus correct registration or initialization through runtime hook symbols such as _M2_SysExceptions_init, _M2_SysExceptions_fini. There are no file-local tests; validation comes from library/runtime integration tests and from exercising the wrapped host functionality.
