# Research: sources/gcc/gcc/m2/mc-boot/GsymbolKey.h

## Purpose
symbolKey.def provides binary tree operations for storing symbols. In practice, this file contributes one narrow piece of the GNU Modula-2 bootstrap compiler or runtime rather than standing alone.

## Important APIs/Data Structures
Exports include `symbolKey_initTree`, `symbolKey_killTree`, `symbolKey_getSymKey`, `symbolKey_putSymKey`, `symbolKey_delSymKey`, `symbolKey_isEmptyTree`, `symbolKey_doesTreeContainAny`, `symbolKey_foreachNodeDo`. Key data-shape declarations include `typedef void (*PROC_t) (void);`; `typedef struct { PROC_t proc; } PROC;`; `typedef void *symbolKey_symbolTree;`.

## Control Flow
The header does not execute logic by itself. Its control-flow role is to define the callable surface and data types that other bootstrap translation units follow at runtime.

## Dependencies
C/C++ dependencies are visible through `config.h`, `system.h`, `stdbool.h`, `GSYSTEM.h`, `GnameKey.h`. The closest companion interface/implementation is `sources/gcc/gcc/m2/mc-boot/GsymbolKey.cc`.

## Integration Points
It participates in the compiler's naming and scope model, which other parser and code-generation modules rely on for stable identifiers.

## Risks
Tree-backed lookup and deletion are order-sensitive; malformed link updates would corrupt symbol storage across later passes.

## Test/Build Signals
The file is generated, so a successful build depends on the mc bootstrap generator and the checked-in generated artifact staying in sync. There are no self-contained tests in this file; the strongest local signal is whether downstream modules compile cleanly against the declared interface. Build sensitivity is visible through headers such as `config.h`, `system.h`, `stdbool.h`, `GSYSTEM.h`, `GnameKey.h`.
