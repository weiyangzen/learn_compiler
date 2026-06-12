# Research: sources/gcc/gcc/m2/mc-boot/Gvarargs.h

## Purpose
varargs.def provides a basic vararg facility for GNU Modula-2. In practice, this file contributes one narrow piece of the GNU Modula-2 bootstrap compiler or runtime rather than standing alone.

## Important APIs/Data Structures
Exports include `varargs_nargs`, `varargs_arg`, `varargs_next`, `varargs_copy`, `varargs_replace`, `varargs_end`, `varargs_start1`, `varargs_start2`, `varargs_start3`, `varargs_start4`. Key data-shape declarations include `typedef void (*PROC_t) (void);`; `typedef struct { PROC_t proc; } PROC;`; `typedef void *varargs_vararg;`.

## Control Flow
The header does not execute logic by itself. Its control-flow role is to define the callable surface and data types that other bootstrap translation units follow at runtime.

## Dependencies
C/C++ dependencies are visible through `config.h`, `system.h`, `stdbool.h`, `GSYSTEM.h`. The closest companion interface/implementation is `sources/gcc/gcc/m2/mc-boot/Gvarargs.cc`.

## Integration Points
It also serves as runtime support that generated or bootstrap code can call without depending directly on platform C library details.

## Risks
The varargs wrappers depend on exact caller-provided byte widths, so mismatched sizes or stale cursors can silently reinterpret memory.

## Test/Build Signals
The file is generated, so a successful build depends on the mc bootstrap generator and the checked-in generated artifact staying in sync. There are no self-contained tests in this file; the strongest local signal is whether downstream modules compile cleanly against the declared interface. Build sensitivity is visible through headers such as `config.h`, `system.h`, `stdbool.h`, `GSYSTEM.h`.
