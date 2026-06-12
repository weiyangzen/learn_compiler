# Research: sources/gcc/gcc/m2/pge-boot/GAssertion.cc

## Purpose
Assertion.mod provides an assert procedure. In practice, this file contributes one narrow piece of the GNU Modula-2 bootstrap compiler or runtime rather than standing alone.

## Important APIs/Data Structures
Exports include `Assertion_Assert`, `_M2_Assertion_init`, `_M2_Assertion_fini`. Key data-shape declarations include `typedef void (*PROC_t) (void);`; `typedef struct { PROC_t proc; } PROC;`.

## Control Flow
There is a single branch of interest: the assertion routine returns immediately when the condition is true, otherwise emits a fixed failure message and aborts via the Modula-2 runtime.

## Dependencies
C/C++ dependencies are visible through `stdbool.h`, `GAssertion.h`, `GStrIO.h`, `GM2RTS.h`. The closest companion interface/implementation is `sources/gcc/gcc/m2/pge-boot/GAssertion.h`.

## Integration Points
It also serves as runtime support that generated or bootstrap code can call without depending directly on platform C library details.

## Risks
These routines sit on diagnostic or abort paths; failures tend to hide the original problem or terminate compilation before buffered state is flushed.

## Test/Build Signals
The file is generated, so a successful build depends on the mc bootstrap generator and the checked-in generated artifact staying in sync. There are no inline tests here; practical validation comes from building the GNU Modula-2 bootstrap toolchain and exercising the compiler passes or runtime wrappers that call into this unit. Build sensitivity is visible through headers such as `stdbool.h`, `GAssertion.h`, `GStrIO.h`, `GM2RTS.h`.
