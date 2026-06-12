# Research: sources/gcc/gcc/m2/mc-boot/GsymbolKey.cc

## Purpose
symbolKey.mod provides binary tree operations for storing symbols. In practice, this file contributes one narrow piece of the GNU Modula-2 bootstrap compiler or runtime rather than standing alone.

## Important APIs/Data Structures
Exports include `symbolKey_initTree`, `symbolKey_killTree`, `symbolKey_getSymKey`, `symbolKey_putSymKey`, `symbolKey_delSymKey`, `symbolKey_isEmptyTree`, `symbolKey_doesTreeContainAny`, `symbolKey_foreachNodeDo`, `_M2_symbolKey_init`, `_M2_symbolKey_fini`. Notable internal helpers include `findNodeAndParentInTree`, `searchForAny`, `searchAndDo`. Key data-shape declarations include `typedef void (*PROC_t) (void);`; `typedef struct { PROC_t proc; } PROC;`; `typedef struct symbolKey_isSymbol_p symbolKey_isSymbol;`.

## Control Flow
Control flow is organized around binary-tree search and mutation helpers. Public entry points either descend the tree to find a node, update links for insertion or deletion, or traverse recursively for predicate checks and in-order callbacks.

## Dependencies
C/C++ dependencies are visible through `config.h`, `system.h`, `stdbool.h`, `GStorage.h`, `GsymbolKey.h`, `GStrIO.h`, `GNumberIO.h`, `GDebug.h`, `GnameKey.h`. The closest companion interface/implementation is `sources/gcc/gcc/m2/mc-boot/GsymbolKey.h`.

## Integration Points
It participates in the compiler's naming and scope model, which other parser and code-generation modules rely on for stable identifiers.

## Risks
Tree-backed lookup and deletion are order-sensitive; malformed link updates would corrupt symbol storage across later passes.

## Test/Build Signals
The file is generated, so a successful build depends on the mc bootstrap generator and the checked-in generated artifact staying in sync. There are no inline tests here; practical validation comes from building the GNU Modula-2 bootstrap toolchain and exercising the compiler passes or runtime wrappers that call into this unit. Build sensitivity is visible through headers such as `config.h`, `system.h`, `stdbool.h`, `GStorage.h`, `GsymbolKey.h`, `GStrIO.h`.
