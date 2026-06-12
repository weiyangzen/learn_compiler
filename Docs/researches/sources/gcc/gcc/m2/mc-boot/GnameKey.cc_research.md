# Research: sources/gcc/gcc/m2/mc-boot/GnameKey.cc

## Purpose
nameKey.mod provides a dynamic binary tree name to key. In practice, this file contributes one narrow piece of the GNU Modula-2 bootstrap compiler or runtime rather than standing alone.

## Important APIs/Data Structures
Exports include `nameKey_makeKey`, `nameKey_makekey`, `nameKey_getKey`, `nameKey_lengthKey`, `nameKey_isKey`, `nameKey_writeKey`, `nameKey_isSameExcludingCase`, `nameKey_keyToCharStar`, `_M2_nameKey_init`, `_M2_nameKey_fini`. Notable internal helpers include `doMakeKey`, `compare`, `findNodeAndParentInTree`. Key data-shape declarations include `typedef void (*PROC_t) (void);`; `typedef struct { PROC_t proc; } PROC;`; `typedef unsigned int nameKey_Name;`.

## Control Flow
Control flow centers on the exported entry points and a small set of local helpers. The generated C++ uses direct branches and loops rather than abstraction-heavy dispatch, which keeps bootstrap behavior close to the source Modula-2 design.

## Dependencies
C/C++ dependencies are visible through `config.h`, `system.h`, `stdbool.h`, `GStorage.h`, `Gmcrts.h`, `GnameKey.h`, `GSYSTEM.h`, `GIndexing.h`, `GStrIO.h`, `GStdIO.h`. The closest companion interface/implementation is `sources/gcc/gcc/m2/mc-boot/GnameKey.h`.

## Integration Points
It participates in the compiler's naming and scope model, which other parser and code-generation modules rely on for stable identifiers.

## Risks
Tree-backed lookup and deletion are order-sensitive; malformed link updates would corrupt symbol storage across later passes.

## Test/Build Signals
The file is generated, so a successful build depends on the mc bootstrap generator and the checked-in generated artifact staying in sync. There are no inline tests here; practical validation comes from building the GNU Modula-2 bootstrap toolchain and exercising the compiler passes or runtime wrappers that call into this unit. Build sensitivity is visible through headers such as `config.h`, `system.h`, `stdbool.h`, `GStorage.h`, `Gmcrts.h`, `GnameKey.h`.
