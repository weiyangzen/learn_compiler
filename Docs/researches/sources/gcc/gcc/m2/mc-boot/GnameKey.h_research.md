# Research: sources/gcc/gcc/m2/mc-boot/GnameKey.h

## Purpose
nameKey.def provides a dynamic binary tree name to key. In practice, this file contributes one narrow piece of the GNU Modula-2 bootstrap compiler or runtime rather than standing alone.

## Important APIs/Data Structures
Exports include `nameKey_makeKey`, `nameKey_makekey`, `nameKey_getKey`, `nameKey_lengthKey`, `nameKey_isKey`, `nameKey_writeKey`, `nameKey_isSameExcludingCase`, `nameKey_keyToCharStar`. Key data-shape declarations include `typedef void (*PROC_t) (void);`; `typedef struct { PROC_t proc; } PROC;`; `typedef unsigned int nameKey_Name;`.

## Control Flow
The header does not execute logic by itself. Its control-flow role is to define the callable surface and data types that other bootstrap translation units follow at runtime.

## Dependencies
C/C++ dependencies are visible through `config.h`, `system.h`, `stdbool.h`, `GSYSTEM.h`. The closest companion interface/implementation is `sources/gcc/gcc/m2/mc-boot/GnameKey.cc`.

## Integration Points
It participates in the compiler's naming and scope model, which other parser and code-generation modules rely on for stable identifiers.

## Risks
Tree-backed lookup and deletion are order-sensitive; malformed link updates would corrupt symbol storage across later passes.

## Test/Build Signals
The file is generated, so a successful build depends on the mc bootstrap generator and the checked-in generated artifact staying in sync. There are no self-contained tests in this file; the strongest local signal is whether downstream modules compile cleanly against the declared interface. Build sensitivity is visible through headers such as `config.h`, `system.h`, `stdbool.h`, `GSYSTEM.h`.
