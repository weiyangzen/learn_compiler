# Research: sources/gcc/gcc/m2/mc-boot/Gmcp5.h

## Purpose
mcp5.def provides an interface to the pass 5 parser. In practice, this file contributes one narrow piece of the GNU Modula-2 bootstrap compiler or runtime rather than standing alone.

## Important APIs/Data Structures
Exports include `mcp5_CompilationUnit`. Key data-shape declarations include `typedef void (*PROC_t) (void);`; `typedef struct { PROC_t proc; } PROC;`.

## Control Flow
The header exposes a single pass entry point. Callers are expected to invoke `CompilationUnit` as one phase in the multi-pass parser pipeline and branch on the returned success flag before proceeding.

## Dependencies
C/C++ dependencies are visible through `config.h`, `system.h`, `stdbool.h`. The closest companion interface/implementation is `sources/gcc/gcc/m2/mc-boot/Gmcp5.cc`.

## Integration Points
It integrates as one parser pass inside the `mcComp`-managed multi-pass compiler.

## Risks
Because the interface only reports a boolean parse result, downstream callers must pair it with external diagnostics to preserve failure context.

## Test/Build Signals
The file is generated, so a successful build depends on the mc bootstrap generator and the checked-in generated artifact staying in sync. There are no self-contained tests in this file; the strongest local signal is whether downstream modules compile cleanly against the declared interface. Build sensitivity is visible through headers such as `config.h`, `system.h`, `stdbool.h`.
